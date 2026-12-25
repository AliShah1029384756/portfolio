# Bus Schedule Optimizer

## Role

Algorithm/optimization project demonstrating mathematical optimization approaches applied to scheduling/assignment-style problems.

## Technical Highlights

- Hungarian algorithm
- MODI method
- Simplex-based optimization
- Example/test cases
- Comparative optimization approaches

## Portfolio Value

Useful evidence of algorithmic thinking, operations-research concepts, mathematical modeling, and implementation of multiple solution strategies.

## Audit Decision

README and project structure were already adequate. No unfinished-code marker or obvious high-value defect justified a code rewrite, so the repository was intentionally frozen.

## Status

**FROZEN / TECHNICAL SUPPORT PROJECT**


## Taxonomy and archive relationship

- **Primary category:** University & Coursework.
- **Secondary tags:** Operations research, optimization, scheduling, mathematical modeling, algorithms.
- **Standalone project repository:** https://github.com/AliShah1029384756/bus-schedule-optimizer
- **Academic archive:** https://github.com/AliShah1029384756/university-course-projects/tree/main/Bus%20Schedule%20Optimizer
- **Canonical role:** Standalone repository is the primary technical showcase; the course collection is the archive/index location.
- **Formal ranking:** Not assigned under the central ranking framework. Earlier qualitative portfolio labels are not verified scores.
- **Remaining checks:** Re-run algorithm test cases, validate assumptions/objective functions, inspect edge cases and confirm team/course attribution.
## Source review update — 25 December 2026

Reviewed the current solver modules and corresponding pytest files. Static review only; no Python tests or independent optimization benchmarks were executed.

### Additional verified findings
- **Hungarian assignment is not guaranteed optimal:** the implementation's `_greedy_assignment` chooses independent zeroes greedily rather than finding a maximum-cardinality matching with augmenting paths. The surrounding loop may therefore continue adjusting a matrix even when a complete matching exists, or fail to establish the true optimum.
- **Iteration cap can return an unfinished result:** the assignment solver breaks after more than 20 iterations and returns the current matrix; the caller proceeds to extract assignments and calculate a total without converting the iteration-limit condition into a failure status.
- **Rectangular assignment padding:** dummy rows/columns are added with zero cost. This is a modeling assumption that should be made explicit for problems where leaving a worker/task unassigned has a non-zero penalty.
- **Simplex test weakness:** the test named `test_unbounded_problem` accepts `unbounded`, `optimal`, or `unknown`, so it does not assert correct unbounded-problem detection.
- **Test scope:** the repository contains separate pytest modules for assignment, transportation and Simplex, but their presence is not evidence that they pass in the current environment. Several assertions check broad feasibility/step text rather than compare a range of results against a trusted solver.

### Assessment
The application remains a useful educational OR GUI with multiple methods and step-by-step explanations. Avoid describing every solver as independently proven optimal until the matching implementation, unbounded detection and edge cases are strengthened and tested against trusted reference cases. No source files were changed and no tests were executed.
