# ideation-toolkit

A structured, skeptical ideation and decision-convergence **Agent Skill** built on 11 core creative techniques plus 4 strategic frameworks.

Works natively with **Claude.ai**, **Claude Code**, **ChatGPT Skills**, **OpenAI Codex**, and **Cursor**—plus a zero-install `STANDALONE.md` for any web chat.

---

## Why This Exists

Asking an LLM to *"give me 10 ideas for X"* produces polite, overly optimistic AI slop. Raw prompting skips problem framing, ignores your real constraints, cheerleads weak premises, and dumps 15 unranked options that leave you more confused than when you started.

`ideation-toolkit` forces the model to act like a **skeptical mentor** instead of a yes-man:

* **Constraint-first, not answer-first:** Extracts your exact goal and binding constraints before generating a single idea.
* **Smart routing, not framework dumping:** Diagnoses the problem and loads only the 2–3 best-fit cognitive lenses.
* **Anti-optimism by design:** Red-teams your premises and attaches a real failure mode to every idea.
* **Convergence over volume:** Narrows to 2–3 contenders, gives you a 48-hour / 1-week falsification test, and asks forcing questions so you can commit.

---

## How It Works (The 3-Phase Workflow)

```text
Fuzzy Problem
   │
   ▼
Phase 1: Incisive Framing & Goal-Lock
   • Refuses to ideate immediately on broad/high-stakes prompts
   • Asks 3–4 sharp multiple-choice questions (reply "1B, 2A, 3C" in 10s)
   • Locks a 1-sentence Goal + binding constraints + non-negotiable floor
   │
   ▼
Phase 2: Diagnose → Route → Red-Team
   • Checks local patterns.md for relevant past lessons (cited transparently)
   • Routes to 2–3 best-fit techniques from references/ (with negative routing)
   • Generates domain-specific moves + immediately flags fragility & hidden costs
   │
   ▼
Phase 3: Question-Driven Convergence
   • Kills the noise → narrows to top 2–3 contenders
   • Exposes real failure modes + cheapest 48-hour / 1-week falsification test
   • Closes with 1–2 forcing questions to eliminate weak paths and commit
```

---

## The Toolkit & Smart Routing

Instead of throwing every framework at the wall, `SKILL.md` diagnoses the problem signal and loads only the relevant module from `references/`:

| Problem Signal | Best-Fit Techniques | Reference Module |
| :--- | :--- | :--- |
| Stuck in a rut, early exploration, groupthink | Brainwriting + Free Association, Lateral Thinking (`Po`), Brutethink | `references/divergent.md` |
| Inherited rules, category inertia, refreshing an existing product | Challenging Assumptions, Bending–Breaking–Blending, SCAMPER | `references/structural.md` |
| Hard trade-off / contradiction, tight resource constraints | TRIZ (40 Inventive Principles), Systematic Inventive Thinking (SIT) | `references/systematic.md` |
| Multi-stage workflow friction, packaging/format, cross-domain transfer | Across the Value Chain, Morphological Analysis, Analogous Design (Synectics) | `references/combinatorial.md` |
| Feature prioritization, growth bets, market positioning | Kano Model, Ansoff Matrix, FCB Grid, Six Paths Framework | `references/strategic.md` |

### Built-In Negative Routing (Guardrails)

* **No `Brutethink` or `Lateral Thinking (Po)`** on high-compliance, safety-critical, or strict security/architecture problems where forced absurdity adds noise.
* **No `TRIZ`** unless there is a genuine contradiction (*improve A without worsening B*). Linear optimizations route to `SIT` or `Across the Value Chain`.
* **No `SCAMPER`** on greenfield, zero-to-one problems—it requires an existing object or workflow to mutate.

---

## Modes

Steer session depth at any time by prefixing your prompt with a mode:

| Mode | Behavior | Example |
| :--- | :--- | :--- |
| `mode: deep` *(default)* | Full 3-phase flow: Framing → Routing & Red-Teaming → Convergence | *"How do we cut B2C support tickets by 40%?"* |
| `mode: quick` | Skips Phase 1 questions; locks goal, runs 2 lenses, asks 1 forcing question | `mode: quick` — *"Make writing LLM evals the path of least resistance."* |
| `mode: workshop` | Generates a 45-minute team facilitation script (silent prompts, timers, vote) | `mode: workshop` — *"8 engineers & PMs on Day-14 churn."* |
| `mode: force [tech]` | Bypasses the router and applies the exact technique(s) you specify | `mode: force TRIZ, SIT` — *"Zero-budget onboarding redesign."* |

---

## How It Compounds (Without Prompt Drift)

Most AI skills stay static—or worse, silently rewrite themselves into brittle edge cases. `ideation-toolkit` uses an explicit, human-in-the-loop memory file (`patterns.md`):

1. **Opt-in writes:** Never auto-edits. Type `save pattern` after a useful session (or after running a 1-week test) to append a strict 4-line entry.
2. **Transparent recall:** On future problems, the skill scans `patterns.md` and explicitly cites any past lesson shaping its routing or red-teaming.
3. **Plain Markdown:** No black-box vector memory—open `patterns.md` anytime to edit, prune, or share your team's playbook.

```markdown
### 2026-12-27 — B2C Support Ticket Reduction
* **Binding Constraint:** Zero engineering bandwidth + 30–60 day deadline.
* **Winning Technique(s):** TRIZ (Preliminary Action, Blessing in Disguise) + SIT (Task Unification).
* **Key Failure Mode / Lesson:** AI doc-bots fail if >65% of tickets require manual backend state fixes; audit 200 tickets before building deflection.
```

---

## Installation

| Platform | How to Install / Load | How to Invoke |
| :--- | :--- | :--- |
| **Claude.ai (Web)** | Download `ideation-toolkit.zip` from [Releases](https://github.com/swpnk/ideation-toolkit/releases/latest) → upload under **Settings → Skills** | Auto-triggers when relevant |
| **ChatGPT (Web)** | Download `ideation-toolkit.zip` from [Releases](https://github.com/swpnk/ideation-toolkit/releases/latest) → upload in **ChatGPT Skills** | Auto-triggers or `@ideation-toolkit` |
| **Claude Code** | `git clone https://github.com/swpnk/ideation-toolkit.git ~/.claude/skills/ideation-toolkit` | Auto-triggers or `/ideation-toolkit` |
| **OpenAI Codex** | Install via Skill Installer or clone into your local skills directory | `/skills` or `$ideation-toolkit` |
| **Any Web Chat (Zero-Install)** | Copy-paste [`STANDALONE.md`](./STANDALONE.md) into Claude, ChatGPT, or Gemini | Start with your problem |

---

## Repository Structure

```text
ideation-toolkit/
├── SKILL.md                 # Core router, 3-phase workflow, modes, and guardrails
├── patterns.md              # Human-editable local learning loop log
├── STANDALONE.md            # Zero-install copy-paste prompt for any web chat
├── TRY_IT.md                # 5 starter prompts across eng, product, career & workshops
├── LICENSE                  # MIT License
└── references/
    ├── divergent.md         # Brainwriting, Lateral Thinking (Po), Brutethink
    ├── structural.md        # Challenging Assumptions, Bending-Breaking-Blending, SCAMPER
    ├── systematic.md        # TRIZ (40 Principles), SIT (Closed-World)
    ├── combinatorial.md     # Across the Value Chain, Morphological Analysis, Synectics
    └── strategic.md         # Kano Model, Ansoff Matrix, FCB Grid, Six Paths
```

---

## Quick Start

Open [`TRY_IT.md`](./TRY_IT.md) for 5 ready-to-run prompts across platform engineering, product friction, career trade-offs, creator strategy, and team workshops.

## Contributing & License

PRs are welcome—especially for domain-specific `references/` packs (e.g., pricing/GTM, system architecture) or new negative-routing rules when you catch a technique misfiring.

Released under the [MIT License](./LICENSE).