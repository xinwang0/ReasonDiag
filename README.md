# ReasonDiag

This is the official dataset repository for the paper **When Robustness is Not Enough: Challenging LLMs with Structural Variants to Expose Reasoning-Pathway Overfitting**. The paper was accepted at **AAAI 2027**.

## What ReasonDiag measures

Language models can handle changes to the wording or numbers of a familiar puzzle while still relying on its canonical solution. ReasonDiag tests whether models adapt when a change to the premises makes that solution invalid. The benchmark uses classic puzzles that require little background knowledge. It pairs edits that change the reasoning pathway with controls that preserve it. Human solvers provide a reference for how accessible each family of variants is.

![A rope-burning example comparing the original puzzle, a numerical change that preserves its solution, and a premise change that calls for a different solution.](figures/reasoning-pathway-case.png)

*Figure 1 from the paper. Doubling the burn time and the target time preserves the original two-rope solution. Giving the solver just one uniformly burning rope invalidates that solution. The revised puzzle can be solved by using the rope's length to measure time.*

Across the 16 models evaluated in the paper, accuracy was 79.5% on the original puzzles. Prototype-balanced accuracy was 76.1% on pathway-preserving variants and 58.1% on reasoning-pathway variants. Human solvers scored above 90% on both variant families.

## Dataset

[`questions.jsonl`](questions.jsonl) contains 40 original puzzles and 216 variants. Each line contains an English question, its ID, its original puzzle ID, and its variant category.

| `question_type` | Category | Count |
| --- | --- | ---: |
| `0` | Original puzzle | 40 |
| `1` | Simplification | 50 |
| `2` | Unsolvability | 45 |
| `3` | Paradigm Change | 53 |
| `4` | Numerical Transformation | 34 |
| `5` | Paraphrasing | 34 |
