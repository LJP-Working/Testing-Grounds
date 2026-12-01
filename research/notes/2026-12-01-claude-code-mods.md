# Claude Code mods I'm using

**Date:** 2026-12-01
**Area:** Claude Code workflows

## What a "mod" is

A mod is a Claude Code plugin that changes Claude Code's own interface instead of (or as well as) adding skills or commands. Mods can draw bars above the prompt, open panes beside the chat, add slash commands, and hook into what Claude does (tool calls, prompts, subagents). They install from GitHub marketplaces:

```
claude plugin marketplace add <owner>/<repo>
claude plugin install <mod>@<marketplace>
```

then `/reload-plugins` to load them.

The main reason I wanted them: when Claude works on a long task, it's hard to tell **what it's doing, how far along it is, and what it's costing**. Each mod below answers one of those questions without me having to ask.

## The mods

| Mod | Source | What it does | Why it helps |
| --- | --- | --- | --- |
| **plan-progress** | [zycck/claude-mods](https://github.com/zycck/claude-mods) | Live progress bar above the prompt with stages and steps, plus soft sounds when Claude needs a decision, hits an error, or finishes. | I can see Claude's plan and where it is in it at a glance. The "needs input" sound means I don't have to watch the screen. |
| **where-am-i** | [hamzafer/claude-code-mods](https://github.com/hamzafer/claude-code-mods) | A live recap above the prompt: the goal, what Claude is doing now, what it's waiting on me for, and what's next. `/where` gives a longer one. | Long chats drift. This keeps the goal and the next step visible, so I notice fast if Claude wanders off. |
| **agent-radar** | hamzafer/claude-code-mods | One line per running subagent or background shell: model, time, tool count, current activity. `/radar` shows every agent and its messages. | Subagents normally run out of sight. This shows what each is doing and whether one is stuck. |
| **usage-meter** | hamzafer/claude-code-mods | Small bars for my plan's 5-hour and 7-day usage, the reset countdown, and the session's cost. | I can see how close I am to my limits before I hit them, and which sessions are expensive. |
| **effortless** | [HeyCubit/effortless](https://github.com/HeyCubit/effortless) | Uses Haiku to pick the reasoning effort for each prompt (low for quick questions, high for hard ones). Also shows how full the context is, how long the prompt cache stays warm, and offers one-click handoff or compaction when a chat gets heavy. | Saves usage on simple prompts without me changing settings. The authors report 21 to 42% lower Opus cost on their coding benchmark; I haven't measured that myself yet. |
| **filetree** | [data-goblin/claude-code-filetree](https://github.com/data-goblin/claude-code-filetree) | An IDE-style file tree pane with git status. Files Claude reads shimmer purple, writes orange, git actions green. | I can watch *where* in the project Claude is working, and catch it editing a file it shouldn't. |
| **snake** | hamzafer/claude-code-mods | Snake in a pane while Claude works; pauses when it's done. Opt-in with `/snake`. | Just for fun while waiting on long tasks. |

## How I've set them up

- In my global `CLAUDE.md` I told Claude to show a plan-progress bar on **every** prompt, even short answers, so I always see the plan first.
- effortless runs with default settings (Haiku as the judge, effort range low to max).
- filetree opens at the start of each session.

## What I learned

- Most of the value is **visibility**. Claude was already doing the work; the mods make its plan, progress, subagents, files, and cost visible while it happens.
- Mods are just plugins with UI hooks, so the same marketplace install flow works for both.
- Several mods all draw above the prompt, so it can get crowded. I may turn some off if it gets noisy.

## Next

- Measure effortless's savings on my own sessions with `/effortless stats`.
- Try building my own small mod (Claude Code has a `plugin-authoring` skill for this).
