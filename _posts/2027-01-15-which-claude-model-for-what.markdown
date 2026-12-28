---
layout: post
title: 'Which Claude model for what - and why switching mid-session is the expensive part'
date: 2027-01-15 22:00:00.00 +01:00
tag: ["AI", "Claude Code", "Automation"]
category: AI
---

I use Claude Code on a subscription, not on the API, so "Opus costs X dollars per million tokens" is not an argument
I care about. What I care about is the usage limit, and how fast a session gets slow and expensive in a way that does
not show on any invoice. So instead of a price table, this post is about what actually burns through a session, with
numbers from my own Claude Code history: 70 sessions between May and December 2026, counted from the transcripts in
`~/.claude/projects/`.
<!--more-->

## What my sessions actually look like

One script over the JSONL transcripts, summing the `usage` block of every model response, deduplicated by message id.
Main conversation and subagents counted separately:

| Model | Where | Share of output tokens | Input served from cache | Avg. context per request |
|---|---|---|---|---|
| Fable 5.1 | main | 49.8% | 97.4% | 282k |
| Opus 5.5 | main | 35.1% | 97.5% | 149k |
| Opus 5.6 | main | 3.5% | 97.1% | 132k |
| Fable 5.1 | subagent | 4.1% | 91.7% | 181k |
| Opus 5.5 | subagent | 3.0% | 94.4% | 131k |
| Haiku 5.5 | subagent | 2.7% | 70.1% | 64k |
| Fable 5.2 | subagent | 1.4% | 84.5% | 142k |
| others | | 0.4% | | |

Two numbers matter more than which model wrote the most.

**97% of the input comes from the cache.** Every request in an agent session resends the whole conversation: system
prompt, tools, `CLAUDE.md`, every file read, every command output. The only reason this is not insane is prompt
caching - the prefix that did not change is read from the cache, and only the new tail is processed fresh.

**The average request carries 130-280k tokens of context.** That is the size of the thing that has to be re-read
when the cache is lost.

Haiku is the odd one out at 70%. It ran only as a short-lived subagent, and a short conversation has fewer requests
that can reuse a cached prefix.

## The expensive move: /model in the middle of a session

This is in the docs, on the prompt caching page, and it is easy to miss:

> Each model has its own cache. Switching with `/model` means the next request reads the entire conversation history
> with no cache hits.

And it is not only the model:

> On most models, changing the effort level mid-session means the next request reads the entire conversation history
> with no cache hits.

Put that next to the table. A switch at the average context size means one request where 150-280k tokens are
processed from scratch instead of being read from cache. Doing it a few times per session - "let me use the big model for this one
question, then back" - is the worst of both worlds.

In my history, only 3 of the 70 sessions switched the main model mid-way.

`opusplan` deserves a mention here. It is an alias that "uses `opus` during plan mode, then switches to `sonnet` for
execution". Nice idea, but by the same rule from the docs, the moment it hands over from plan to execution it is a
model switch, with a fresh cache for the new model. Worth it for one big plan followed by a long execution, not for
bouncing in and out of plan mode.

## Pick at the start, then delegate

What follows from that:

**Decide model and effort when the session starts.** Big, unclear task - debugging something nobody understands, a
design question, a migration - the strongest model. A well-defined change in a repo I know - the default is fine.
Effort defaults to `medium` on Opus 5.5 and later, Sonnet 5.5 and later, Fable 5.2 and Haiku 5.5. Fable models also
have `xhigh` and `max`.

**Need one deep answer, not a different session? Ask for it in the prompt.** The docs:

> Include `ultrathink` anywhere in your prompt to request deeper reasoning on that turn without changing your
> session effort setting.

**Need cheap, bulky work done - send it to a subagent.** A subagent has its own context, and its model is chosen
separately, so the main conversation keeps its model and its cache. A project subagent in `.claude/agents/` with
`model: haiku` in the front matter is enough for "grep through these forty files and tell me where X is set". The
order the docs give for which model a subagent gets:

1. the `model` parameter of that one invocation,
2. the `model` field in the subagent's definition,
3. the `CLAUDE_CODE_SUBAGENT_MODEL` environment variable,
4. the model of the main conversation.

Two surprises while reading that page. Built-in Plan and general-purpose subagents inherit your model. Built-in
Explore, with a Claude subscription, "runs on the Opus model that the `opus` alias resolves to" - so the read-only
search agent is not automatically the cheap one. And `/tasks` shows which model a running subagent is using, so
you do not have to guess.

## Fast mode on a subscription

Fast mode makes a supported model "up to 2.5x faster at a higher cost per token". On a Pro or Max plan the docs are
blunt about how it is paid for: "fast mode bills to usage credits only". So it is not a free speed-up of your plan,
it is extra spending, on top of the subscription.

## What is not in the docs

How much faster one model uses up the plan limit than another - the docs I checked do not give a number, so
this post does not either. What they do say is that the session and weekly windows are "shared across all models", and that there are
model-specific messages such as hitting an Opus limit - in which case switching to a different model family keeps
you working. `/usage` shows the plan limits and what counted against them; that is the number to look at.

## The short version

- Choose model and effort at the start of the session. Do not toggle them mid-session.
- One hard question: `ultrathink` in the prompt, not a model switch.
- Bulky side work: a subagent with its own `model:`, so the main session keeps its cache.
- Check what a subagent runs on with `/tasks`. Explore is not Haiku.
- On a subscription, fast mode is paid extra.

Next Friday, the last one in this series: guardrails - what actually stops an agent from doing the thing you told it
not to do in `CLAUDE.md`.

Sources: [model configuration](https://code.claude.com/docs/en/model-config),
[prompt caching](https://code.claude.com/docs/en/prompt-caching),
[subagents](https://code.claude.com/docs/en/sub-agents), [fast mode](https://code.claude.com/docs/en/fast-mode),
[costs](https://code.claude.com/docs/en/costs). Checked in December 2026.
