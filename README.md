# ideation-toolkit

A structured, skeptical ideation and decision-convergence Agent Skill built on 11 core creative techniques (inspired by Dr. Pavan Soni's *Everyday Creativity*) plus 4 strategic frameworks.

Instead of dumping 10 cheerful, unusable ideas on a fuzzy prompt, `ideation-toolkit` acts like a mentor: it locks your goal and constraints first, routes to the 2–3 best-fit cognitive lenses, red-teams every idea for real failure modes, and forces convergence with a 1-week falsification test.

## Installation

| Platform | How to Install / Load | How to Invoke |
| :--- | :--- | :--- |
| **Claude.ai (Web)** | Upload `ideation-toolkit.zip` under **Settings -> Skills** | Auto-triggers when relevant |
| **Claude Code** | Clone into `~/.claude/skills/ideation-toolkit` (or `.claude/skills/` in a repo) | Auto-triggers or `/ideation-toolkit` |
| **ChatGPT (Web)** | Upload `ideation-toolkit.zip` in **ChatGPT Skills** | Auto-triggers or `@ideation-toolkit` |
| **OpenAI Codex** | Install via Skill Installer or drop folder into your skills directory | `/skills` or `$ideation-toolkit` |
| **Any Web Chat (Zero-Install)** | Copy-paste `STANDALONE.md` into Claude, ChatGPT, or Gemini | Start with your problem |

## How It Compounds (Without Prompt Drift)

Most AI skills stay static—or worse, silently rewrite themselves into brittle edge cases. `ideation-toolkit` uses an explicit, human-in-the-loop memory file (`patterns.md`):

1. **You control what gets saved:** Say `save pattern` after a useful session (or after running a 1-week test) to log a 4-line entry: constraint, winning technique, and real-world failure mode.
2. **Transparent recall:** On future problems, the skill checks `patterns.md` and explicitly tells you when a past lesson is shaping its routing or red-teaming.
3. **Plain Markdown:** No black-box vector memory—open `patterns.md` anytime to edit, prune, or share your team's playbook.

## Quick Start

Check `TRY_IT.md` for 5 starter prompts across engineering, product, career, creator strategy, and team workshops.
