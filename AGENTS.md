## Code Quality & Architecture Standards

Working code and passing tests are the baseline, not the finish line. Before finalizing any change, review your code for long-term maintainability and structure—not just correctness.

### Structural Review Checklist
After writing or modifying code, explicitly check and refine for:
1. **Single Responsibility & Cohesion:** Break up functions, classes, or modules doing too many unrelated things. Keep related logic together and separate distinct concerns.
2. **Clarity Over Cleverness:** Optimize for the next engineer reading the code. Use clear, descriptive names; avoid obscure one-liners, deep nesting, or premature micro-optimizations. Use early returns to flatten control flow.
3. **Right-Sized Abstractions:** Do not leave duplicated business logic scattered around, but do not over-engineer speculative abstractions for one-off needs either. Follow the Rule of Three before introducing shared helpers or layers.
4. **Clean Boundaries & Dependencies:** Minimize tight coupling. Keep side effects (I/O, network, state mutations) at the edges and core logic pure/predictable where practical. Match existing repository patterns and conventions rather than inventing parallel ones.
5. **Failure Modes & Edge Cases:** Handle errors explicitly and meaningfully—no silent swallowing, generic catch-all blocks, or brittle assumptions about inputs.
6. **Minimal Surface Area:** Keep diffs focused. Do not introduce dead code, unused imports, speculative config flags, or unrelated refactors.

### Output Expectation
When completing a task, include a brief **Structural Review** note summarizing:
- Any structural improvements you made during your self-review.
- Any architectural trade-offs or tech debt intentionally left out of scope (and why).
