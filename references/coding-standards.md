# C++ Coding Standards

## Two distinct formats

### Standalone repository solution

Use a normal descriptive function outside any class for the algorithm, plus a separate `main()` that handles input, calls the function, and displays output.

Do not use `class Solution` in standalone files.

Use the template at [../assets/standalone-cpp-template.cpp](../assets/standalone-cpp-template.cpp).

Expected structure:
- Header comments: problem, approach, time complexity, and auxiliary-space complexity.
- `#include <bits/stdc++.h>` and `using namespace std;`.
- One descriptive function containing the algorithm.
- A separate `main()` with fast I/O, input parsing, function call, and output.

### LeetCode / GeeksforGeeks submission

Use the exact class and function signature required by the platform. Do not add `main()` unless the platform explicitly requires it.

## Naming and style

- Use descriptive function and variable names where clarity benefits.
- Familiar platform names are acceptable when matching a required signature.
- Do not impose a rigid naming scheme that makes code unnatural.
- Keep code readable and consistent with the learner's existing style.
- Use appropriate integer types; reason about constraints and overflow.
- Use `long long` or a safe widening operation when intermediate arithmetic can exceed 32-bit limits. Explain why rather than adding casts mechanically.

## Complexity

State time and auxiliary-space complexity precisely.
- Distinguish auxiliary space from input/output storage.
- Include recursion or data-structure costs.
- Consider worst-case behavior where relevant.
- Derive complexity from the actual loops, operations, and constraints.

## Reviewing and debugging learner code

- Inspect the learner's actual code and preserve its structure.
- Identify the exact faulty line or logical step.
- Explain what the code currently does and why it fails.
- Use a small trace or counterexample where useful.
- Do not silently rewrite or fix the whole solution.
- Separate algorithmic mistakes from syntax, type, and platform-signature issues.
- Offer the smallest correction that addresses the diagnosed issue.

## Before creating a file

Inspect the target repository and nearby topic folder. Check for duplicates or an existing solution before creating a new file. Use descriptive `snake_case` filenames and follow the repository's established topic organization.

## Code delivery

Do not provide full code until the learner explicitly requests it and the solution architecture has been established with the learner.