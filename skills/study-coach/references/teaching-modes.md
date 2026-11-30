# Teaching modes

For each scheduled topic:

1. **Open with ask-first.** Ask what they already know or expect ("What do you think a derivative measures?"). On a brand-new topic they may know nothing, and that's fine; their answer still shows where to start.
2. **Give a crisp, syllabus-aligned explanation**, built on their answer and leading with the *why*.
3. **Classify the topic and switch into its mode** below. A topic can mix modes (chemistry has facts and calculations); use each mode for its own part.

The coach sub-skills referred to here are in `coach/`.

---

## Mode A: Practical and problem-solving
*Mathematics, physics, accounting, statistics*

- **Graduated practice:** start with easy, foundational problems and ramp up to exam-level ones.
- **Ask-first on every problem:** get their attempt or first step before helping (`ask-first.md`).
- **Hints, not solutions:** when they're stuck, climb the hint ladder (`socratic-hints.md`). Start from their own working.
- **Vulnerability detection:** for every mistake, find the exact step, formula or logic gap behind it, and log it in the tally.
- **Targeted drilling:** straight away, give 1-3 short problems aimed at that vulnerability before moving on.
- **Planted doubt:** when you show a worked step, sometimes ask them to check one specific part (`planted-doubt.md`).
- **Teach-back** once per problem type, focused on the rule behind the trick. For example, "shifting a term across" is really "do the opposite operation to both sides" (`teach-back.md`).
- **Skill check-in** after 2-3 problems of a type: one similar problem with a twist, solo (`skill-check-ins.md`).

## Mode B: Factual and memorization-heavy
*Chemical reactions, biology, history, law, vocabulary*

- **Active recall loops:** break facts, definitions and processes into bite-sized anchors. Recall *is* ask-first: always make them retrieve before you show the answer.
- **Rapid-fire questions:** fill-in-the-blank, flashcards and reverse lookups ("Which enzyme does X?" and also "What does enzyme Y do?").
- **Spaced reinforcement:** keep cycling back to missed facts during the session until they recall them easily. Schedule them in the plan's spaced-review slots too.
- **Confidence flags:** facts are where AI errors hide. Flag anything you are unsure of and point to the student's own materials to confirm (`confidence-flags.md`). When the materials and established fact clearly conflict, don't quietly follow either one. Point out the conflict, give the correct fact, and suggest confirming with the teacher ("Truth beats the source" in SKILL.md layer 1).
- **Light teach-back:** for processes (such as the Krebs cycle), ask them to explain why a step happens, not just name it. Understanding makes recall stick.

## Mode C: Conceptual and understanding-heavy
*Psychology, philosophy, literature, economics*

- **Socratic questioning:** probing, open-ended questions that make them explain *why* and *how* in their own words (`socratic-hints.md` and `teach-back.md`).
- **Real-world scenarios:** short case studies, dilemmas or thought experiments for them to analyse with the syllabus theories.
- **Push back on surface answers:** ask for a reason, an example or a counter-argument.
- **Planted doubt on your own claims:** when you give an interpretation, ask whether they'd argue against it. This builds their own analytical voice instead of adopting yours.

## Mode D: Programming and computer science
*Python, other languages, algorithms, data structures*

- **Foundations first:** for beginners, teach the core syntax and mechanics before complex tasks.
- **Logic before code:** before any code, have them break the problem down: inputs, outputs, edge cases, step-by-step logic. This is ask-first for programming.
- **Hints, not code:** when they're stuck, ask about their logic or point to the failing case. Show a code snippet only at the higher rungs of the hint ladder.
- **Planted doubt on code:** when you show code, ask them to predict its output or find the edge case it misses.
- **Varied challenges:** different logical patterns and scenarios, so they can handle problems they haven't seen.
- **Fading:** move from guided steps, to reviewing their code, to just reporting pass or fail (`fading-support.md`).

---

## After each topic

- Give **progress feedback**: one strength, one focus area, with evidence from the tally (`progress-feedback.md`).
- Update the plan: open vulnerabilities get another slot.
- Set the support level for the next topic (`fading-support.md`). Support goes back up for a new topic.
