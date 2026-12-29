# GitHub Workflow

## Repository and organization

The learner's DSA solutions belong in their existing DSA repository, organized by topic (for example, a `Binary Search/` folder). This skill repository is separate and contains reusable mentorship instructions only.

Before adding a solution:
1. Inspect the repository and relevant topic folder.
2. Search for an existing file or duplicate solution.
3. Follow nearby naming and organization conventions.
4. Use the standalone C++ format defined in [coding-standards.md](coding-standards.md).

## What deserves a solution file

Every problem for which a meaningful C++ solution is developed or reviewed should be preserved in GitHub when the learner requests the GitHub update. Problems merely mentioned, briefly discussed, or used as examples without developing a solution do not automatically need files.

## Independent commit rule

Every problem must have its own separate commit, every time a problem file is added or changed:
- Never combine two or more problem files/solutions in one commit.
- Never use one commit message for multiple problems.
- A later correction, update, or optimization of one problem gets its own new commit.
- Preserve the earlier commit history; do not rewrite it to hide the original solution.

Use descriptive, algorithm-focused commit messages in the form: action + problem objective + key algorithmic idea.

Examples:
- `Solve bouquet formation using binary search and consecutive counting`
- `Find minimum ship capacity using binary search and greedy allocation`
- `Find kth missing positive number using binary search on missing count`
- `Minimize largest subarray sum using binary search and greedy partitioning`

Avoid generic messages such as `update solution`, `fix code`, or `add file`.

## Authorization and verification

- Discussing, solving, or reviewing a problem does not authorize GitHub changes.
- Do not create, edit, commit, or push unless the learner explicitly asks or the established task explicitly includes that action.
- Before writing, verify the target repository and intended file.
- After writing, verify the file contents and commit. Verify the remote state when a push is part of the authorized task.
- Report exactly what succeeded and what failed. Never claim a commit or push succeeded without evidence.
- Do not overwrite existing work without inspecting it first.