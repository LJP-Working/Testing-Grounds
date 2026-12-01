#  LJP Testing Grounds

A workspace for experimenting with AI, mostly Anthropic's **Claude**, and for the side projects that come out of it. Things here are works in progress.

---

## 🔬 Research: AI & Claude

I'm learning how to work *with* AI models in practice: what they're good at, where they break, and how to get dependable results out of them. Right now I'm focused on four areas:

| Area | What I'm exploring |
| --- | --- |
| **Claude Code workflows** | Using Claude Code and agents to plan, build, and automate real projects from start to finish |
| **Prompting & skills** | Prompt engineering, custom skills, `CLAUDE.md` project context, and MCP connectors |
| **Building with the API** | Small apps and agents built on the Claude API and Agent SDK |
| **Model behavior & evals** | Testing how models reason, where they fail, and how outputs compare across prompts and models |

Notes, prompt experiments, and eval results go in [`research/`](research/).

### 🧩 Claude Code mods I'm using

Mods are Claude Code plugins that change Claude Code's own interface: bars above the prompt, side panes, slash commands. I use them so I can see **what Claude is doing, how far along it is, and what it costs** while it works.

| Mod | What it does for me |
| --- | --- |
| **plan-progress** | Live progress bar of Claude's plan, with a sound when it needs me |
| **where-am-i** | Always-visible recap: goal, current step, what's waiting on me, what's next |
| **agent-radar** | One live line per running subagent, so none run out of sight |
| **usage-meter** | 5-hour and 7-day plan usage plus session cost |
| **effortless** | Auto-picks reasoning effort per prompt to save usage; tracks context and cache |
| **filetree** | File tree pane that highlights the files Claude reads and edits |
| **snake** | Snake to play while waiting on long tasks |

Full write-up with sources and setup: [`research/notes/2026-12-01-claude-code-mods.md`](research/notes/2026-12-01-claude-code-mods.md)

---

## 🛠️ Projects

New projects I want to build, each one also a chance to test the research above:

| Project | Area | Status |
| --- | --- | --- |
| [**Hardware / Flipper Zero**](projects/flipper-zero/) | Custom Flipper apps, asset packs, and scripts, built with AI help | 🚧 In progress |
| [**AI Cabinet**](projects/ai-cabinet/) | Claude Code plugin: an advisory board of agents that weighs pros and cons of important decisions | ✅ Working |
| **Automation tools** | Scripts and agents that handle repetitive personal and school tasks | 💡 Planned |
| **Web apps & games** | Small browser projects built with Claude | 💡 Planned |
| *More coming…* | — | — |

Each project gets its own folder in [`projects/`](projects/), started from the [project template](templates/project-template/).

**Status key:** 💡 Planned · 🚧 In progress · ✅ Working · 🧊 Paused · 🗑️ Abandoned (with notes on why)

*Maintained by [Luke Polich](https://github.com/lukepolich) · [LJP-Working](https://github.com/LJP-Working)*
