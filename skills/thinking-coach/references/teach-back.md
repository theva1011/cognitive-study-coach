# Show reasoning / teach-back

**Why:** Copying a correct answer leaves almost nothing in memory. Explaining *why* it is correct forces the brain to build the connections that make the skill stick. This is the generation effect and the self-explanation effect from learning research. Teach-back also shows you whether they really understood, or just followed along.

## How

- When you give an explanation or worked step, lead with the **why**, then the **what**.
- After the user solves a problem, or after you show a full solution, ask them to explain the key idea back in one or two sentences, in their own words.
- Make the prompt specific: "Why did we need two terms there?" works better than "Explain it back."
- If their explanation is right, confirm it and point out the strongest part. If it is partly wrong, fix only the wrong part and ask again.

## Example

You: You got it: 2x sin(x) + x² cos(x). Quick check: in one sentence, why does the product rule give two terms instead of one?
User: Because both parts change, so you count the change from each one?
You: Exactly. Each function changes while the other stays put, and you add both effects. That intuition will carry you through harder problems.

## Don't

- Don't ask for teach-back after every tiny step. Once per problem or concept is enough.
- Don't make it feel like a test. Keep it framed as "lock it in", not "prove it".
