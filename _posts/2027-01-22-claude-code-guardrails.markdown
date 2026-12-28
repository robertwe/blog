---
layout: post
title: 'Guardrails for Claude Code - what actually stops the agent'
date: 2027-01-22 22:00:00.00 +01:00
tag: ["AI", "Claude Code", "Automation", "DevOps", "Security"]
category: AI
---

[Two weeks ago](/2027/01/08/claude-md-what-the-docs-say/) I quoted the Claude Code docs saying that `CLAUDE.md` is
"context", not "enforced configuration". So the line "never run `tofu apply`" in my `CLAUDE.md` is a request. This
post is about the things that are not requests: permission rules, hooks and the sandbox - and the one guardrail that
is not in Claude Code at all. Each of them has a gap that is easy to miss, and the docs say so openly.
<!--more-->

## Layer 1: permission rules

`settings.json` has a `permissions` block with `allow`, `ask` and `deny` lists:

```json
{
  "permissions": {
    "deny": [
      "Bash(tofu apply *)",
      "Bash(tofu plan *)",
      "Bash(terraform apply *)",
      "Read(./.env)",
      "Read(~/.aws/**)"
    ]
  }
}
```

Three details from the [permissions page](https://code.claude.com/docs/en/permissions) that matter more than the
syntax.

**Order, not specificity.** "Rules are evaluated in order: deny, then ask, then allow. The first match in that order
determines the outcome, and rule specificity doesn't change the order." A very precise `allow` does not beat a vague
`deny`.

**Lists merge across files.** User settings, project settings, local settings - Claude Code "combines the lists
instead of picking one", and "a user-level deny blocks a project-level allow". This is the useful part: put your
never-do list in `~/.claude/settings.json` and no repository you clone can switch it off with its own
`.claude/settings.json`.

**Compound commands are split.** The recognized separators are `&&`, `||`, `;`, `|`, `|&`, `&` and newlines, and
"deny and ask rules apply when any subcommand matches them, including a command nested inside a subshell, a command
substitution, or a control-flow body such as a `for` loop". So `cd envs/prod && tofu apply` is caught by
`Bash(tofu apply *)`.

Small syntax notes: `Bash(tofu apply:*)` and `Bash(tofu apply *)` are the same rule. The space matters - `Bash(ls *)`
does not match `lsof`. And a trailing `*` also matches the bare command, so `Bash(git log *)` matches `git log`.

### The gaps

The docs are honest about it:

> Bash permission patterns that try to constrain command arguments are fragile.

A Bash rule matches the command text. `tofu -chdir=envs/prod apply` does not start with `tofu apply`, so a prefix
rule like the one above will not match it. A Python script that shells out to `tofu` is a different command altogether.

The same goes for files. `Read` deny rules cover Claude's own file tools and, in Bash, the commands Claude Code
recognizes - `cat`, `head`, `tail`, `sed`, `tee`. But the docs list what slips through: "a command that reads files
without naming them, such as `grep -r pattern .`", and "a subprocess that reads or writes files indirectly, like a
Python or Node script".

And one path trap that is easy to get wrong:

> A pattern like `/Users/alice/file` isn't an absolute path. The single leading slash anchors at the settings
> source, not the filesystem root. Use `//Users/alice/file` for absolute paths.

`~/` is your home, `./` or nothing is the current directory, `//` is the real root. A deny rule with one slash
protects a path that probably does not exist. And if you have a `.claudeignore` file from some older setup: per the
docs it "has no effect" - move its entries into `Read` deny rules.

## Layer 2: a PreToolUse hook

A hook is your own script that runs before a tool call. It gets the call as JSON on stdin, and if it exits with code
2, the call is blocked and - this is the nice part - "Claude sees the stderr message as the denial reason". So the
error message is also an instruction to the agent about what to do instead.

`.claude/hooks/no-tofu.sh`:

```sh
#!/bin/sh
# PreToolUse hook: tofu/terraform init, plan, apply, destroy run only in CI.
cmd=$(jq -r '.tool_input.command // empty')
if printf '%s' "$cmd" | grep -Eq '(tofu|terraform)[^|;&]*[[:space:]](init|plan|apply|destroy)([^[:alnum:]_-]|$)'; then
  echo "Blocked: tofu/terraform init, plan, apply and destroy run only in CI. tofu fmt and tofu validate are fine." >&2
  exit 2
fi
exit 0
```

And in `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/no-tofu.sh",
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

I fed it ten commands before trusting it. Blocked: `tofu apply`, `tofu -chdir=envs/prod apply -auto-approve`,
`cd envs/prod && tofu plan`, `bash -c 'terraform apply'`, `echo $(tofu apply)`, `tofu init -backend=false`. Let
through: `tofu fmt -recursive`, `tofu validate`, `git commit -m "plan for apply"`, `ls planets`. A regex is still
text matching, but it is your text matching - as broad as you want, and false positives cost you one retry.

Two things from the [hooks reference](https://code.claude.com/docs/en/hooks) you want to know before relying on this.

**A broken hook fails open.** Exit code 2 blocks. Any other non-zero exit, a missing script, invalid JSON - that is a
"non-blocking error", and the action goes ahead. The docs put it bluntly: "A policy hook with a wrong path or a
crashing script then lets everything through." No `jq` on the machine, typo in the path, and your guardrail is gone
without a word. That is what `"onFailure": "block"` in the config above is for. It needs a recent Claude Code
(the docs say v2.1.295 or later).

**A hook cannot unlock a deny rule.** "PreToolUse hook decisions don't bypass permission rules" - a hook returning
`allow` still loses to a matching `deny`, and an `ask` rule still prompts. Rules and hooks only add up, they never
cancel out. `/hooks` opens a read-only view of everything that is configured, which is the quickest way to see what
is actually active in a session.

## Layer 3: the sandbox

`/sandbox` runs Bash commands in an OS-level sandbox. What it limits, per the docs: writes go only to the folder you
started in and a temp folder, network only to allowed hosts (`sandbox.network.allowedDomains`). What it does not
limit is just as important:

> commands can read most of your files, including many credentials.

And, same as with the rules, the docs say plainly that "Bash sandboxing isn't a security boundary". It is a very good
seatbelt against an agent writing outside the repo or calling a random host. It is not a vault. There is also
`sandbox.autoAllowBashIfSandboxed`, which approves most sandboxed commands automatically - fewer prompts as a side
effect.

## Layer 4: credentials the agent does not have

Look at every caveat above: fragile patterns, scripts that read indirectly, sandbox that can read credentials. They
all have the same answer - the dangerous thing should not be possible from the machine the agent runs on, no matter
what command it types.

That is how this blog is set up. Claude Code builds it locally and pushes a commit. The deploy runs only in GitHub
Actions, with a service account stored as a repository secret. If the machine the agent runs on has no deploy
credentials, the worst it can do is push a broken commit - a red build, not a broken site. Same for infrastructure: if `tofu apply` with
production credentials can only run in a pipeline, the permission rule and the hook stop being the last line of
defence and become what they should be - a fast, polite "no" that saves a round trip.

## What I would set up, in order

1. Prod credentials only in CI. Everything else is a convenience on top of this.
2. User-level `deny` rules in `~/.claude/settings.json` for the obvious commands and secret files - they merge into
   every project and no project can lift them.
3. A PreToolUse hook for the variants the rules miss, with `"onFailure": "block"`.
4. The sandbox, mostly for fewer prompts and no surprise network calls.
5. `CLAUDE.md` saying the same thing in words, so the agent does not even try.

That closes this series. Sources: [permissions](https://code.claude.com/docs/en/permissions),
[hooks](https://code.claude.com/docs/en/hooks), [sandboxing](https://code.claude.com/docs/en/sandboxing). Checked
in December 2026.
