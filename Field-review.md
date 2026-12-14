# Field v0.4 · Adversarial review

**13 December 2026 · Internal AI review and finite evidence · Specialist review invited**

## Mean · Which rank is being counted?

[Mean](Mean.pdf) applies to quadratic readouts of circuits whose intermediate values can have arbitrary degree. The zero mask contributes to the expectation. A single AND of independent bits is a useful sharpness check. The nonzero output mask has polar rank two, the zero mask has rank zero and their mean is one.

- **A failed shortcut.** A scalar term can vanish while its contraction is nonzero. Dropping the gate in that case can destroy the preceding identity. Page 12 gives a four-gate example. Ignoring the overlap also gives an invalid charge of 36/8 in place of 32/8 in the control.
- **Counting dependence.** The main sample covers 3,003 circuits and 42,574 masks. Only six contraction stops were nonzero. The 60 changes of basis in the targeted test are variants of one structure. The identity test checks 7,904 basis elements in 501 graphs.
- **Extending a selection.** Fixing the original signal coordinates can block an extension. The revised proof selects counts before choosing the vectors together. The selection program encountered 20 presentations where fixed original coordinates were insufficient.
- **What is independent?** The single-field corollary uses the mean theorem on a prefix. It does not require the separate simulation for an arbitrary companion. Either result can be examined without Pivot.

## Batch · Why multiplying the single-job result is unsafe

[Batch](Batch.pdf) uses the refined inequality (11) on page 9 of Mean and its representative criterion. Bounding each job separately would allow the same gates to be charged several times. Here an output combination might involve several jobs before any one of them is independently available. The proof needs both the relative count and the scan.

| Check | Coverage | Failure it targets |
| --- | --- | --- |
| Relative count | 17,024 presentations and 51,712 splits | Treating a mixed readout as pure after projection |
| Group removal | 20,561 ordered bases, 321 joint removals | Rounding unrelated bounds separately |
| Integrated scan | 112 runs, 832 prefixes, 75 bypassed signals | Discarding a value still needed by a later gate |
| Polynomial case | Odd lengths through 1,023 and all 16,384 input pairs at length seven | Extending square-free factorisation to repeated factors |

There is no bound of 1,719 **per job** here. The proposed 571-bit batch floor is 1,702 per independent product with separate output. No equality of general optimal costs is inferred. Neither the sum of products alone nor repeated multiplication by a common operand meets the hypotheses.

Separate Claude reviews examined Pivot, the independent cross-check of the 3.0311 refinement, Mean and Batch. Claude Opus 5.5 contributed review only. The finite checks below test selected parts of the arguments.

## Pivot · What the checks establish

[Paper](Field.pdf) · [Alternative derivation](Pivot-crosscheck.pdf) · [Programs and logs](Field-supplement.zip)

The common point of failure is (5), on page 3. The numerical checks start after the analytical reduction. A mistake in the reduction would survive agreement between the two calculations.

| Question | Evidence and limit |
| --- | --- |
| Does the choice of pivots matter? | The reverse scan keeps the last nonzero coordinate for every label assignment. In the cubic-output test, simply taking the first three coordinates failed on every circuit. A left-to-right basis failed on one. |
| Does nonlinear reuse break the derivation? | The tests cover 15 constructed cubic-output circuits, 8,064 masks and 408 pairs of radii. Some intermediate signals have degree five. These are small examples. |
| Can the argument handle imperfect answers? | The partial-agreement program covers 45 circuits and 135 weighted tests at readout ranks 0, 1 and 2. Dropping Fourier positivity produces a violation of (1). |
| What if the refinement fails? | The shorter argument through page 4 gives the proposed coefficient 3.0118 independently of pages 5–6. The stronger success guarantee uses the refinement. |
| Can the 571-bit calculation establish optimality? | At 1,718 gates the four-radius ratio is below 0.935. At 1,719 the same parameters give a value above one. The second result is inconclusive. It supplies no circuit. |

### Why there are two margin calculations

The paper uses right-endpoint rectangles for the normaliser and tangent bounds for the maximum. With the displayed conservative constants the two margins exceed 0.00010489 and 0.00020594. The target is 0.0001. The alternate derivation evaluates the integral in closed form and counts all stationary points. Using tighter inputs it obtains margins above 0.00013713 and 0.00026551. Both sets clear the same threshold. A sample grid by itself would leave the points between samples unchecked.

The initial Claude review checked the shorter proof and the finite example, leaving parts of the stronger analysis open. A later review examined the independent calculation of the stronger margins. Both derivations still rely on the analytical reduction in (5). Neither is a machine-checked proof.

### Scope

The general result on page 8 assumes small affine correlations. Cubing is quadratic in binary coordinates. Inversion uses a Kloosterman sum estimate. The field multiplication argument needs neither that estimate nor an assumption on matrix multiplication. This work does not claim superlinear growth, a speed improvement or priority.
