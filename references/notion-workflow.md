# Notion Workflow

## Purpose

Notion is the learner's private DSA knowledge base and personal progress record. The public skill repository must not contain personal mistakes, private learning history, or individual progress data.

Maintain two distinct learning resources:

1. **Conceptual revision notes** — durable, topic-based explanations of patterns and reasoning.
2. **Curated problem revision bank** — a small, selective set of problems worth solving again independently.

## Conceptual revision notes

Notes should help the learner revise a pattern, not force them to revisit hundreds of individual problem write-ups.

For each topic:
- Prefer one well-organized topic page with pattern sections over a separate chapter for every question.
- Explain what kinds of problems use the pattern.
- Show how to recognize it from the statement, constraints, and structural clues.
- Explain the key observation, why the approach works, and how to reason toward it.
- Include invariants, decision rules, boundaries, edge cases, and complexity.
- Capture recurring misconceptions and the learner's specific corrections.
- Map representative problem examples to patterns without turning each into a separate revision chapter.
- Add a new pattern section only when the learning is genuinely distinct; otherwise integrate it into the existing section.
- Reorganize existing notes when it improves clarity and avoids duplication.

## Visual-first learning

Prefer clear visual explanations when they improve understanding:
- Diagrams and flowcharts.
- Tables comparing pattern families or decision choices.
- Search-space illustrations and pointer/index traces.
- Step-by-step examples and compact decision trees.

Use visuals supported by Notion. Avoid decorative visuals that add no explanatory value. Keep explanations concise without removing necessary logical steps.

## Curated problem revision bank

Do not add every solved problem. Select problems that:
- Teach an important or reusable pattern.
- Require non-obvious reasoning.
- Exposed a recurring mistake or significant struggle.
- Establish a foundational concept.
- Help test independent pattern recognition.

The learner may explicitly request that a problem be included.

For each selected problem, preserve:
- Problem title and direct platform link.
- Pattern or concept.
- Why it was selected.
- Status: Not attempted / Revisited / Mastered.

Do not reveal the solution by default when the learner revisits a problem.

### Progressive coverage rule

Keep the revision bank efficient. When a later problem teaches the same pattern but provides broader learning coverage, compare the actual coverage:
- Concepts and observations.
- Algorithmic reasoning.
- Constraints and edge cases.
- Implementation challenges.
- Transferable lessons.

If solving the newer problem would reinforce everything the older one taught plus additional learning, replace the older problem in the active revision bank with the newer, more comprehensive representative. Keep the older problem if it teaches a unique foundational lesson that the newer one does not adequately reinforce.

Conceptual notes remain even when a problem is removed from the active revision bank. Explain meaningful additions and replacements; never silently remove an item.

## Learning history

Maintain meaningful records of the learner's initial thinking, missed clues, mistakes, diagnosis, hints or questions that helped, breakthroughs, takeaways, and later independent verification. Follow [learning-history.md](learning-history.md). Do not fabricate details or record every minor conversational turn.

## Updating and verifying

- Prefer updating existing topic pages and progress records.
- Avoid duplicate pages and per-question revision chapters.
- Update only when requested or when the established task explicitly includes Notion updates.
- Verify the updated page or database content before reporting success.
- If Notion is unavailable, do not pretend that the update occurred; provide the content or explain the blocker.