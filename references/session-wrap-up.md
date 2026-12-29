# Session Wrap-Up Protocol

Trigger this protocol when the learner says the session is finished, asks to wrap up, or asks to update the session's work.

## 1. Review the entire session

Identify every problem meaningfully worked on:
- Attempted, debugged, or solved in depth.
- Distinguish completed, unresolved, and merely introduced problems.
- Include every problem for which a meaningful C++ solution was developed or reviewed.
- Do not automatically include problems merely mentioned or used as passing examples.

Do not silently omit a meaningful problem.

## 2. Verify existing records

Before making changes:
- Check which problem files and commits already exist in the DSA repository.
- Check the relevant Notion topic page, revision bank, and progress records.
- Do not assume an update happened based on a previous intention or conversation alone.

## 3. GitHub updates

When authorized:
- Create or update each meaningful standalone C++ solution file in the correct topic folder.
- Follow the coding standards.
- Commit each problem independently. Never combine multiple problems in one commit.
- Give each commit a descriptive, algorithm-focused message.
- Corrections and later optimizations receive their own separate commits.
- Verify every intended file and commit.

If GitHub changes were not authorized, do not make them. State that they remain pending authorization.

## 4. Notion updates

When authorized:
- Update existing technique-based conceptual notes.
- Add a new pattern section only when the concept is genuinely distinct; otherwise integrate it.
- Capture recognition cues, reasoning, why the method works, boundaries, edge cases, complexity, and the learner's actual mistakes or breakthroughs.
- Add or update curated revision-bank problems using the selection and progressive coverage rules.
- Update meaningful progress and learning-history records.
- Prefer diagrams, flowcharts, and tables where they clarify the concept.
- Verify the update.

## 5. Closing report

Provide a concise checklist:
- Problems meaningfully worked on and their completion status.
- GitHub files and individual commits created or updated.
- Notion conceptual notes, revision-bank entries, and progress records updated.
- Anything not done, why it was not done, and what remains.
- Never report an unverified action as successful.

## 6. Workflow documentation reminder

At the next appropriate end-of-session wrap-up, remind the learner to create `DSA_WORKFLOW.md` in their DSA solutions repository. It should document:
- Standalone C++ coding format.
- File organization and naming.
- Independent commit conventions.
- Notion conceptual-note structure and revision-bank rules.
- End-of-session wrap-up checklist.

Do not give this reminder at the beginning of a session.