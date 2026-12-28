---
layout: post
title: 'CLAUDE.md - seven details from the docs that are easy to miss'
date: 2027-01-08 22:00:00.00 +01:00
tag: ["AI", "Claude Code", "Automation"]
category: AI
---

My global `CLAUDE.md` has a line that says never run `tofu plan` or `tofu apply`. It has been there for months. The memory page of
the Claude Code docs, read top to bottom instead of skimmed, has a few details that change how such a file should
look. Not in a "the agent ignores my file" way, in a "there is a better place for half of this file" way. Here are the seven things, each with the quote,
because I do not want to be the next blog post that invents behaviour.
<!--more-->

## 1. It is a user message, not the system prompt

It is easy to assume `CLAUDE.md` is glued into the system prompt. It is not:

> CLAUDE.md content is delivered as a user message after the system prompt, not as part of the system prompt itself.

And the sentence right next to it is the one every team should print out:

> Claude treats CLAUDE.md files and auto memory as context. They aren't enforced configuration. To block an action
> regardless of what Claude decides, use a PreToolUse hook instead.

So my "never run `tofu apply`" line is a request. A strong one, the model follows it, but a request. The wall is a
different mechanism and it gets its own post in two weeks. For now: if breaking a rule would cost you money or data,
`CLAUDE.md` is the wrong file for it.

## 2. Rules can be scoped to paths

Probably the most useful one. Next to `CLAUDE.md` there is `.claude/rules/`, a directory of Markdown files.
A rule without front matter loads at start, same as `CLAUDE.md`. A rule with `paths:` loads only when it is relevant:

```markdown
---
paths:
  - "modules/**/*.tf"
  - "envs/**/*.tf"
---

- Pin provider versions with `~>`, never a bare `>=`.
- Every removed resource gets a `removed` block, not a silent delete.
- No hardcoded account IDs - use `data "aws_caller_identity"`.
```

When does "relevant" happen? The docs are precise:

> A path-scoped rule loads when Claude uses the Read, Write, or Edit tool on a matching file. It also loads when
> Claude views a matching file with a Bash command that counts as a read, such as `cat` or `head` on a single file.

And the catch:

> If Claude changes a matching file with a shell command such as `sed -i`, the path-scoped rule doesn't load.

In a mixed repo - Go service, OpenTofu, a bit of CI YAML - this means the Go conventions stop costing tokens while
the agent edits HCL, and the other way round. The root `CLAUDE.md` can shrink to what really applies everywhere. There is
also a personal variant, `~/.claude/rules/`, for rules that follow you into every project.

## 3. Subdirectory files load late, parent files load early

`CLAUDE.md` files above the directory you started in are loaded at launch. The ones below are not:

> Instead of loading them at launch, Claude Code loads each one once Claude reads, writes, or edits another file in
> that subdirectory.

Order matters too - closer to where you launched is read last, and `CLAUDE.local.md` comes after `CLAUDE.md` in the
same directory. `CLAUDE.local.md` is still supported, by the way, it is not deprecated. It is the right place
for "my local Postgres runs on 5433", things that are true only on my machine.

In a monorepo, where someone else's `CLAUDE.md` in a sibling package is not your business, there is
`claudeMdExcludes` - glob patterns matched against absolute paths, and the arrays merge across settings layers.

## 4. Imports are relative to the file, and stop at four hops

`@docs/conventions.md` inside `CLAUDE.md` pulls that file in. The less obvious part:

> Relative paths resolve relative to the file containing the import, not the working directory. Imported files can
> recursively import other files, with a maximum depth of four hops.

Imports from outside the project trigger an approval dialog the first time, and if you decline they stay disabled.
And an `@something` inside backticks or a code block stays literal, so a code sample in `CLAUDE.md` does not
accidentally import half your repo.

## 5. HTML comments are free

> Block-level HTML comments (`<!-- maintainer notes -->`) in CLAUDE.md files are stripped before the content is
> injected into Claude's context.

Small, but very handy. Why a rule exists, who asked for it, the ticket that caused it - all of
that goes into a comment above the rule. Humans reading the file get the history, the model gets only the rule, and
the context does not pay for the archaeology:

```markdown
<!-- Why: plans and applies run only in CI, with CI credentials. -->
- Never run `tofu plan` or `tofu apply`. `tofu fmt` and `tofu validate` are fine.
```

Comments inside code blocks are kept, which is what you want.

## 6. It survives /compact, auto memory only partly

After a long session, compaction squashes the history into a summary. The project `CLAUDE.md` is not part of that
squash:

> Project-root CLAUDE.md survives compaction: after `/compact`, Claude re-reads it from disk and re-injects it into
> the session. Rules with `paths:` frontmatter load again on demand.

Auto memory - the notes Claude writes itself into `~/.claude/projects/<project>/memory/` - has a budget that is easy to
miss:

> the first 200 lines or 25KB of `MEMORY.md`, whichever comes first, load at session start.

The topic files next to it are read on demand. So `MEMORY.md` should stay an index, one line per note, and the
content goes into the files it points to. If your index grows past 200 lines, the bottom of it is silently not there.

## 7. You can check what actually loaded

Two commands worth running when the agent behaves like it never read the rules:

- `/memory` lists the `CLAUDE.md`, `CLAUDE.local.md` and memory locations for the session, and lets you open them.
- `/context all` shows the context usage, with a "Memory files" list - if your rule file is not there, it was not
  loaded, and no amount of rewording will help.

For the paranoid there is an `InstructionsLoaded` hook, which the docs describe as a way "to log which CLAUDE.md and
rules files are loaded, when they load, and why". And a newer one, `/doctor prompt-audit`, which looks for
"instructions written for older models, references to files or commands that don't exist, and files that contradict
each other" - and changes nothing until you ask it to.

## What belongs in CLAUDE.md, then

- The few rules that apply to every single request: commit message format, "facts only, say I don't know",
  never-run commands (as a reminder, the enforcement lives elsewhere).
- An `@import` of a conventions file you already keep for humans, instead of a copy of it.
- Nothing language- or directory-specific. That goes to `.claude/rules/` with `paths:`.

Next Friday: which Claude model for what, with numbers from my own sessions - and why switching models in the middle
of a session is more expensive than it looks.

Sources: [Claude Code memory docs](https://code.claude.com/docs/en/memory),
[commands](https://code.claude.com/docs/en/commands). Checked in December 2026 - this moves fast, re-check before
you rely on a detail.
