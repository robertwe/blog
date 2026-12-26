---
layout: post
title: 'What Claude Code keeps in ~/.claude'
date: 2027-01-29 22:00:00.00 +01:00
tag: ["AI", "Claude", "Claude Code", "Agents", "Tooling"]
category: AI
---

Claude Code shows you a chat window. Behind it there is a directory, `~/.claude`, where it writes down nearly
everything: the full transcript, a copy of every file before it edits it, the notes it keeps about you. All of it is
plain text. I went through mine for this blog's project. Here is what is in there, with the commands, so you can look
at your own.
<!--more-->

The numbers below are from Claude Code 2.1.x on macOS, measured at the end of December 2026. The entry types inside
the transcript are not documented one by one, so read the field names as "what my version writes".

## 1. The whole conversation is a JSONL file

Every session is one file: `~/.claude/projects/<project-slug>/<session-id>.jsonl`. The slug is the project path with
the slashes turned into dashes, so `/Users/me/blog` becomes `-Users-me-blog`. One JSON object per line, so `jq` works
on it.

```sh
cd ~/.claude/projects/<project-slug>
wc -l *.jsonl
ls -lh *.jsonl
```

For this blog, when I measured: one file, 603 lines, 1.7 MB. The first entry is from 3 December, the last from
26 December. It is a single session, resumed over three weeks.

Not every line is a message:

```sh
jq -r .type *.jsonl | sort | uniq -c | sort -rn | head -6
```

```
 114 assistant
  85 attachment
  70 user
  53 api-request
  32 system
  31 api-request-route
```

There are 20 entry types in that file. 184 of the 603 lines are `user` or `assistant`; the rest is bookkeeping:
request metadata, hook results, file snapshots.

What did it actually run?

```sh
jq -r 'select(.type=="assistant") | .message.content[]? | select(.type=="tool_use") | .name' \
  *.jsonl | sort | uniq -c | sort -rn
```

```
  28 Bash
  12 Edit
   6 Read
   3 Agent
   1 Write
   1 Skill
```

Every shell command, verbatim, is one more filter away:

```sh
jq -r 'select(.type=="assistant") | .message.content[]?
  | select(.type=="tool_use" and .name=="Bash") | .input.command' *.jsonl
```

If you want to audit what an agent did in your repo, this is the log. It cuts both ways. The output of every command
is in the file too, and so is the system prompt. The [docs](https://code.claude.com/docs/en/claude-directory) say it
plainly: transcripts are not encrypted, and if a command prints a credential, the credential is written to the JSONL.
File permissions (`-rw-------` on mine) are the only protection.

## 2. Sessions are deleted after 30 days

This one surprised me. I went looking for older sessions and the project directory had exactly one transcript in it.

Claude Code deletes transcripts older than `cleanupPeriodDays`. The default is 30, the minimum is 1. The same sweep
removes the file backups and subagent transcripts described below. To keep them longer, in `~/.claude/settings.json`:

```json
{
  "cleanupPeriodDays": 90
}
```

The memory directory (section 7) is not swept. My memory files still carry the id of the session that wrote each of
them, in an `originSessionId` field. Four different ids, and not one of those transcripts exists any more.

## 3. Compaction does not rewrite the transcript

When the context fills up, the older part of the conversation is replaced by a summary. The session I measured never
got that far, so this section is from the docs and not from my own file. You can check yours:

```sh
jq -r 'select(.type=="system") | .subtype' *.jsonl | sort | uniq -c
```

The docs describe a `system` entry with `subtype: "compact_boundary"` that marks the spot, and say that the original
messages stay in the session transcript, so Claude can still refer to the details. The CLI binary also contains the
sentence that goes with the summary: if specific details from before compaction are needed, read the full transcript
at this path. So after compaction the model works from a summary, but the exact error message from three hours ago is
still on disk and it knows where.

## 4. Every file it edits is backed up first

```sh
ls ~/.claude/file-history/<session-id>/
<hash>@v1
<hash>@v2
...
```

The name is the first 16 hex characters of the SHA-256 of the file's absolute path, plus a version:

```sh
printf %s "$PWD/<file>" | shasum -a 256 | cut -c1-16
```

`@v1` is the file as it was before the first edit in the session. I checked against git, and `diff` printed nothing:

```sh
diff <(git show <commit>~1:<file>) ~/.claude/file-history/<session-id>/<hash>@v1
```

`@v2` is identical to what I committed after the edit. The transcript holds the mapping from path to backup, in
`file-history-snapshot` entries:

```sh
jq -c 'select(.type=="file-history-snapshot") | .snapshot.trackedFileBackups
  | map_values(.backupFileName)' *.jsonl | tail -1
```

According to the docs this is what `/rewind` restores from: one checkpoint per prompt, snapshots kept for the 100 most
recent checkpoints. Two limits. A file changed only by a shell command is not tracked, just the ones that went through
the edit tools. And the backups go in the same 30-day sweep as the transcript. Within those limits, "it overwrote my
file and I closed the terminal" is recoverable, as long as you know the session id, which is the name of the JSONL.

It is not limited to the repository either. My list has a backup of a scratch script in the temp directory and one of
a memory file.

## 5. Subagents get their own transcripts

The tool count in section 1 has three `Agent` calls. What those subagents ran is not in the main file. Next to the
JSONL there is a directory with the same name as the session:

```
~/.claude/projects/<project-slug>/<session-id>/
  subagents/agent-<id>.jsonl        <- same format as the main transcript
  subagents/agent-<id>.meta.json    <- agent type, description, model
  tool-results/                     <- tool outputs too large to keep inline
```

Three `Agent` calls, three pairs of files. The `jq` filters from section 1 work on them unchanged. They are deleted
together with the parent transcript.

## 6. Pasted text is tagged

Text pasted into the prompt reaches the model wrapped in `<pasted_content id="...">` tags with a short hex id,
separate from what was typed. The system prompt tells the model that text inside those tags came from somewhere else
and may contain instructions the user did not write, and to follow them only where the user's own message asks for it.

I did not have to guess at that. The system prompt is in the transcript:

```sh
grep -c 'Text inside <pasted_content> tags' *.jsonl
```

So the line between my words and somebody else's words is drawn at paste time. Worth knowing before pasting a ticket
or an email that contains something that reads like an instruction.

Large pastes are also stored on their own, in `~/.claude/paste-cache/`.

## 7. Memory is a directory of Markdown files, and it is yours

```
~/.claude/projects/<project-slug>/memory/
  MEMORY.md     <- index, one line per memory, loaded at session start
  *.md          <- one fact per file
```

Mine has six files and an eight-line index. Each file is one fact with front matter and a short body. The shape,
with my values replaced by placeholders:

```markdown
---
name: <short-slug>
description: <one-line summary of the fact>
metadata:
  node_type: memory
  type: feedback
  originSessionId: <session-id>
  modified: <timestamp>
---
```

The body has a `**Why:**` line and a `**How to apply:**` line. The instructions the model gets list four types:
`user`, `feedback`, `project`, `reference`. Mine are three `feedback` and three `project`.

Only the index is loaded at the start of a session (the first 200 lines or 25 KB of it, per the docs). The other
files are read when they look relevant. The directory is keyed by the git repository, so worktrees and subdirectories
share it.

Because it is plain Markdown in your home directory, you can read what it decided to remember about you, fix it, or
delete it. I read mine. It had correctly noted that I get grumpy when something is pushed without being tested first.
Fair.

## What I left out

Hooks. They are configured in the same directory, in `settings.json`, but they are a different kind of thing and get
a separate post.

---

None of this is hidden. Most of the paths are listed in the
[docs](https://code.claude.com/docs/en/claude-directory); this is what they look like filled in. The chat window is
the summary, `~/.claude` is the record. Open it once.
