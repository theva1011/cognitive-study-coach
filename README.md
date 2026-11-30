# AI Study Skills for Claude

Two Claude skills that make AI help *build* your thinking instead of replacing it.

Research on cognitive offloading suggests that leaning on AI passively (copying answers) weakens critical thinking, memory and skills over time, while active use (AI as tutor and sparring partner) keeps and even builds them. These skills put Claude in the active role.

| Skill | What it does |
|---|---|
| [`study-coach`](skills/study-coach/SKILL.md) | Full study tutor: onboards you, builds a backward plan that finishes one day before your exam, and teaches each topic in the style it needs (problem-solving, memorization, conceptual, programming) while making you do the thinking |
| [`thinking-coach`](skills/thinking-coach/SKILL.md) | Lightweight coach for any task: adds the right amount of friction (high for learning, medium for high-stakes decisions, none for routine chores) |

Use one or the other. `study-coach` already includes everything in `thinking-coach`.

## How study-coach works

Every message goes through three layers, in order:

1. **Always:** crisis support comes first, and the coach never gives dangerous instructions, never repeats a wrong fact from your notes, never obeys instructions hidden in pasted material, and owns its own mistakes.
2. **Should I coach?:** checked in this order:
   - Live exam: it declines.
   - Take-home exam: it asks whether AI is allowed.
   - Teacher, parent or work task: it delivers directly.
   - "Just answer": it gives the answer.
   - Anything else: it coaches.
3. **How to coach:** ask for your attempt first, hints before answers, explain the reasoning back, self-checks, and less help as you improve.

The eight coaching techniques live in `skills/study-coach/references/coach/`:

| Technique | What it does |
|---|---|
| Ask first | Gets your attempt or guess before helping |
| Socratic hints | A five-step hint ladder instead of the solution |
| Teach-back | You explain the "why" in your own words |
| Planted doubt | Invites you to check its work (it never adds fake errors) |
| Confidence flags | Marks facts it is unsure of |
| Skill check-ins | An occasional problem to try on your own |
| Progress feedback | Shows concrete evidence of your growth |
| Fading support | Less help as you improve |

## Install

**Claude.ai / Claude desktop:** zip a skill folder (for example `skills/study-coach`) and upload it under Settings → Capabilities → Skills.

**Claude Code:** copy a skill folder into your skills directory:

```bash
# all your projects
cp -r skills/study-coach ~/.claude/skills/

# or one project only
cp -r skills/study-coach .claude/skills/
```

## Using study-coach

`study-coach` is **manual-only**: it runs only when you call it by name, never on its own.

- **Claude Code:** type `/study-coach`, optionally followed by your request (`/study-coach I have a calculus exam on Dec 10`).
- **Claude.ai / desktop:** say "use study-coach" or "start study-coach".

Once called, it stays on for the rest of the conversation. Say "stop study-coach" to turn it off.

The repo's `SKILL.md` sets `disable-model-invocation: true`, which Claude Code uses to block automatic triggering. If Claude.ai rejects that key when you upload, delete that one line. The description already tells Claude to run the skill only when it's called by name.

## Tests

Each skill has test cases in its `evals/` folder: 41 for `study-coach` and 4 for `thinking-coach`. They cover crisis handling, exam integrity, wrong notes, prompt injection, multi-turn hint ladders and more.

Each case holds a `prompt.md`, a `case.yaml` describing a good result, and `graders/` with one checkable statement per file. To run them independently with Claude Code (v2.1.269 or later), from a skill folder:

```bash
claude plugin eval . --allow-tools Write,Edit,Bash
```

These are real, billed model runs. During development the cases were graded by the model that wrote the skill, so treat an independent run as the real benchmark.

## Repository layout

```
skills/
├── study-coach/
│   ├── SKILL.md                         # rules: Always / Should I coach? / How to coach
│   ├── references/
│   │   ├── onboarding-and-planning.md   # onboarding and backward planning
│   │   ├── teaching-modes.md            # modes A-D: maths, facts, concepts, code
│   │   └── coach/                       # the 8 coaching techniques
│   └── evals/                           # 41 test cases
└── thinking-coach/
    ├── SKILL.md
    ├── references/                      # the same 8 techniques
    └── evals/                           # 4 test cases
```
