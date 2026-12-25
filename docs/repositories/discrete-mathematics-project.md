# Discrete Mathematics — Four C++ Coursework Exercises

> **Record status:** README and representative source inspected; full exercise-by-exercise validation remains outstanding.  
> **Primary category:** University & Coursework  
> **Source folder:** https://github.com/AliShah1029384756/university-course-projects/tree/main/Discrete%20Project  
> **Browser adaptation:** https://alishah1029384756.github.io/AliShah1029384756/demos/university-discrete/  
> **Case study:** https://alishah1029384756.github.io/AliShah1029384756/projects/university-discrete.html

## Identity and attribution

- **Deliverable:** Four C++ console exercises for Discrete Mathematics coursework.
- **README report label:** Group 13.
- **Individual contribution and group-member responsibilities:** **Unknown — verify**.

## Verified scope

The folder README identifies:
1. Relation-property checks using a matrix: reflexive, symmetric, antisymmetric and transitive.
2. Graph vertex-degree counting and graph-walk sequence classification.
3. DFS-based bipartite graph two-colour checking across components.
4. Evaluation of propositional Boolean expressions using p, q and r.
- A Word report is included alongside the C++ source folders.

## Technology and structure

- C++ console programs.
- Separate Visual Studio project folders for each question.
- Matrix-based relation checks, graph traversal and Boolean expression evaluation.

## Source-level limitation recorded

The README warns that the graph-walk source classifies sequences by repeated vertices and endpoints but does not verify that every consecutive vertex pair is an actual graph edge. Preserve this limitation when describing the project.

## Browser preview boundary

The portfolio preview is a browser adaptation, not the original C++ executable. Its behavior and limitations must not be represented as a direct execution of the coursework binaries.

## Remaining verification

1. Build each Visual Studio project with a compatible toolchain.
2. Test relation properties against known matrices and edge cases.
3. Validate graph input and bipartite checks across disconnected graphs.
4. Verify Boolean expression truth tables.
5. Confirm team attribution and report/source consistency.

## Ranking

**Overall score:** Not assigned.  
**Confidence:** Medium for the documented exercise scope; correctness and full runtime behavior remain to be validated.

## Change log

- 2026-12-23 — Initial record created from README, directory structure and representative relation-check source.

### Four-program direct C++ source audit — 25 December 2026

Inspected all four README-listed main.cpp files under Qno.1 through Qno.4. This is a static source review only.

**Qno.1 — Relation properties**
- Implements matrix checks for reflexive, symmetric, antisymmetric and transitive properties.
- Matrix is fixed at 10×10, but n is not validated. Values outside 1–10 can cause out-of-bounds access; non-binary matrix values are accepted even though prompts specify 0/1.
- Symmetry/reflexivity/transitivity suggestions are printed as candidate pair changes; the program does not apply changes or recompute the relation.
- Antisymmetry suggestions can print the same offending unordered pair in both directions; transitivity suggestions can repeat the same missing pair for multiple intermediate vertices.
- Input extraction failure is not handled.

**Qno.2 — Graph degrees and walk classification**
- Uses a fixed 100×100 undirected adjacency matrix and degree counters. addEdge() increments degrees even if the same edge is entered more than once; there is no endpoint or count validation.
- Path arrays and visited arrays have capacity 100, but vertex count, edge endpoints, path size and vertex labels are not checked for valid ranges. Empty path access in isClosedWalk() is unsafe.
- isPath() only checks that vertices are not repeated; it never checks that consecutive vertices are connected by graph edges. isSimplePath() simply calls isPath(), so the two classifications are identical.
- isSimpleCircuit() checks every path element for uniqueness, including the repeated first/last vertex required for a closed circuit; therefore a normal simple circuit is rejected by this check.
- Classification checks simple path before circuit categories, making the distinction unreliable. The README/browser preview correctly notes the missing edge validation.

**Qno.3 — Bipartite graph**
- DFS two-colouring iterates all vertices, so disconnected components are considered. Self-loops are detected as colour conflicts.
- Graph constructor does not validate negative/oversized vertex counts; addEdge() does not validate endpoint ranges.
- conflictingVertices is allocated with capacity V, but recursive conflict unwinding can append multiple vertex entries per stack level; the fixed V-sized buffer can overflow on some conflict paths.
- The dynamically allocated adjacency matrix is never freed: Graph has no destructor; compiler-generated copying would also be unsafe for the owning raw pointer.
- Recursive DFS can exhaust the call stack on sufficiently large/deep graphs. The source includes queue but uses DFS.
- Input failures and allocation failures are not handled.

**Qno.4 — Propositional logic**
- Implements four Boolean expressions: !(p || q), !p && !q, (p || q) && !r, and !(p || (!q && r)). The first two intentionally depend only on p and q.
- Validates p, q and r as 0/1 before evaluation; non-binary values terminate the program. Failed/non-numeric extraction is not handled.
- The expressions are direct Boolean implementations; no automated truth-table regression test or independent expected-output comparison was performed.

**Overall boundary:** These four exercises demonstrate introductory relation properties, graph representation/traversal and propositional logic. They are coursework exercises, not a general-purpose graph or relation library. No Visual Studio/MSBuild compilation, runtime execution, sanitizer/memory test, truth-table comparison or academic report content review was performed in this audit. The report filename identifies Group 13, but individual authorship/contribution remains unconfirmed.
