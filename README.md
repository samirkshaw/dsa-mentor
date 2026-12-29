# DSA Mentor

A portable AI skill for structured C++ Data Structures and Algorithms mentorship. Its purpose is to develop independent problem-solving ability through learner-first reasoning, precise diagnosis, pattern recognition, and durable learning records.

## What it does

- Lets the learner explain their own approach before the mentor offers a solution.
- Uses incremental hints only when requested.
- Diagnoses the exact point where reasoning or code fails instead of silently rewriting it.
- Establishes the algorithm, correctness intuition, edge cases, and complexity before code.
- Tracks meaningful learning history: initial thinking, missed clues, mistakes, diagnosis, interventions, breakthroughs, and independent verification.
- Maintains conceptual, pattern-oriented revision notes and a selective problem revision bank.
- Defines consistent C++ standalone and platform-submission conventions.
- Provides explicit GitHub, Notion, and session wrap-up workflows.

## Repository structure

```text
dsa-mentor/
├── SKILL.md
├── references/
│   ├── mentorship-method.md
│   ├── learning-history.md
│   ├── coding-standards.md
│   ├── github-workflow.md
│   ├── notion-workflow.md
│   └── session-wrap-up.md
└── assets/
    └── standalone-cpp-template.cpp
```

## Personal data and privacy

This repository contains reusable mentoring instructions and templates only. It must not contain an individual learner's private progress, mistakes, personal learning history, or Notion exports.

Keep personal learning records in a private workspace (for example, the learner's own Notion workspace). An AI tool can read or update those records only when the relevant integration, permissions, and user authorization are available. The skill does not itself provide persistent memory or grant access to external accounts.

## Compatibility

The skill uses the open Agent Skills-style directory structure and Markdown instructions. It is intended to be portable across AI tools that support this format or can be configured to load equivalent instructions. Tool-specific installation, discovery, and connector setup may differ between platforms.

## Use

Load or install this skill in an AI environment that supports Agent Skills. Make sure the environment also has access to the learner's C++ repository and private Notion workspace if those workflows are needed.

Start a DSA problem by sharing the problem statement and then explaining your own understanding or approach. The mentor is instructed not to reveal a solution merely because a problem statement was pasted.

## Design principle

**Track demonstrated understanding, not merely completed questions.**

The objective is not to maximize the number of solved problems with AI. It is to improve the learner's ability to recognize patterns, reason independently, and solve unfamiliar problems.

## License

No license has been added yet. Until a license is selected and committed, the repository should be treated as having no explicit open-source reuse permission.
