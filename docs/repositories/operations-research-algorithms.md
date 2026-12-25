# Operations Research — Python and C++ Algorithm Collection

> **Record status:** README and folder structure inspected; algorithmic correctness and numerical validation outstanding.  
> **Primary category:** University & Coursework  
> **Source folder:** https://github.com/AliShah1029384756/university-course-projects/tree/main/Operations%20Research

## Identity and attribution

- **Deliverable:** Coursework collection of Operations Research algorithms.
- **Individual/team contribution:** **Unknown — verify**.

## Verified scope

The README describes Python and C++ implementations covering:
1. Linear programming graphical method.
2. Simplex method.
3. Big M method.
4. Tableau-based sensitivity analysis.
5. Primal-to-dual conversion.
6. Assignment problem using a Hungarian-style reduction approach.
7. Transportation methods: Northwest Corner, Least Cost and Vogel's Approximation.
8. 0/1 integer linear programming with Branch and Bound.
9. Stage-wise dynamic programming for shortest/longest path.
10. 0/1 and fractional knapsack.
11. Travelling Salesman Problem with Branch and Bound.

## Technology and structure

- Python implementation: `python/or_algorithms.py`.
- C++ implementation: `cpp/or_algorithms.cpp`.
- Interactive console scripts in both languages.

## Evidence boundaries

The README says the project is intended for learning/coursework and notes that some advanced topics are educational implementations rather than industrial-strength solvers. Numerical tolerance is used in several methods. Do not claim a general-purpose optimization solver or production-grade numerical reliability.

## Remaining verification

1. Run both implementations.
2. Compare each algorithm against known textbook test cases.
3. Validate infeasible, unbounded, degenerate and edge-case inputs where applicable.
4. Check numerical tolerances and output explanations.
5. Confirm team attribution and course requirements.

## Ranking

**Overall score:** Not assigned.  
**Confidence:** Medium for documented topic coverage; correctness and numerical robustness unverified.

## Change log

- 2026-12-23 — Initial record created from README and folder structure.

### Archive README cross-check — 25 December 2026

The current archive README describes parallel Python and C++ interactive implementations covering 11 topic groups: graphical linear programming, Simplex, Big M, tableau sensitivity analysis, duality, assignment, transportation (Northwest Corner/Least Cost/VAM), 0/1 branch and bound, stage-wise dynamic programming, knapsack and TSP branch and bound. The README characterizes these as educational implementations and notes limitations versus industrial-strength methods. This confirms the documented topic inventory, not numerical correctness, individual authorship or team contribution; test against known cases and confirm attribution.

## Detailed source audit — 25 December 2026

### Python implementation

The current `python/or_algorithms.py` contains named functions for graphical LP, Simplex maximization, Big M, tableau sensitivity analysis, primal-to-dual conversion, Hungarian-style assignment, Northwest Corner, Least Cost, VAM, binary ILP branch-and-bound, staged shortest/longest path, 0/1 and fractional knapsack, and TSP branch-and-bound. This confirms that these routines are present in source; it does not establish numerical correctness or robust handling of all inputs.

Source-level risks observed during inspection:
- The graphical LP routine evaluates a finite set of candidate corner points but does not test whether the objective is unbounded along a feasible ray. It can therefore report a finite “optimal” point for an unbounded problem.
- The Simplex routine constructs slack variables for all constraints and assumes a maximization problem with suitable non-negative RHS values; it does not parse constraint operators or normalize negative RHS values.
- Big M uses a fixed finite penalty (M = 10000), so correctness can depend on coefficient scale; infeasibility is not explicitly established by checking whether artificial variables remain positive at termination.
- The Hungarian-style assignment routine greedily selects available zeros after row/column reductions but does not implement the complete Hungarian augmenting/covering procedure; it can fail to find a complete or minimum-cost assignment.
- Transportation balancing mutates the passed lists, and input dimensions/non-negative supply-demand assumptions are not validated comprehensively.
- Input parsing and invalid/malformed dimensions are not consistently guarded.

### C++ implementation

The C++ menu advertises 14 numbered operations. Six have concrete routine bodies: graphical LP, Simplex maximization, Northwest Corner transportation, 0/1 knapsack, fractional knapsack and TSP branch-and-bound. The other eight menu options call `feature_placeholder()` and explicitly say they are only implemented in the Python suite: Big M, sensitivity analysis, duality, assignment, least-cost transportation, VAM, binary ILP and staged dynamic programming. The README's broad dual-language wording must not be interpreted as full feature parity.

Additional source-level risks observed:
- C++ graphical LP has the same finite-corner limitation for unbounded feasible regions.
- The C++ Simplex routine assumes a standard maximization form with slack variables and suitable RHS values; it does not support general inequality/equality normalization.
- Fractional knapsack divides value by weight without guarding zero or negative weights.
- TSP uses a fixed `INF = 9999` sentinel and adds the return edge without checking whether that edge is absent; inputs with larger legitimate costs or missing return edges can be mishandled.
- Input validation and edge-case handling are limited.

### Evidence status and recommended wording

- Safe description: “Coursework collection of Operations Research algorithms, with broader Python routines and a partial C++ implementation.”
- Do not claim that every algorithm is implemented in both languages, fully correct, or industry-ready.
- This was static source inspection only. No compilation, sample-case test suite, numerical benchmark or course-attribution check was performed in this pass.

### Next technical verification

1. Correct the README's language-parity claim and mark C++ placeholders explicitly.
2. Test each Python routine against hand-calculated textbook cases, including infeasible and unbounded LPs, assignment tie cases, unbalanced transportation and edge cases.
3. Compile C++ and test the six implemented routines separately.
4. Decide whether to implement the eight C++ placeholders or accurately retain the partial-implementation scope.
5. Confirm team attribution and the user's own contribution from coursework evidence.

### Additional Python source findings — 25 December 2026

Further static inspection of the remaining Python routines found:
- Staged shortest/longest-path reconstruction assumes a reachable final-stage node. If the selected endpoint has no predecessor, reconstruction can insert `None` and later fail; zero stages or empty node layers are also not guarded.
- Fractional knapsack computes `value / weight` and later `take / weight` without rejecting zero/negative weights.
- The primal-to-dual converter assumes a simplified sign pattern for primal variables: every type other than the literal `free` is treated as non-negative. It does not model non-positive primal variables, and malformed dimensions/operators/objective values are not validated.
- Binary ILP branch-and-bound assumes maximization with binary variables and constraints of the form `a·x <= b`; it does not support arbitrary constraint senses or minimization. Input row lengths are not checked.
- 0/1 knapsack assumes non-negative integer capacity and weights; negative weights can produce invalid indexing, and input dimensions are not validated.
- TSP treats values at or above 9999 as unavailable for outbound edges, but does not check the final return edge before adding it. Thus a missing return edge can be counted as a large finite tour cost rather than making the tour infeasible.
- The transportation routines assume the entered supply, demand and cost matrix dimensions match the declared source/destination counts. They do not comprehensively reject negative quantities or malformed matrices.

These are code-inspection findings, not observed runtime failures. They should be verified with executable regression tests before being represented as confirmed bug reports.
