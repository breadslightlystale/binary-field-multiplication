# Referee brief · Field v0.4

Please report the earliest unsupported implication with its page and equation. Separate a failure in a finite test from a counterexample to a theorem. Earlier work in the same model is welcome.

## Mean · Mean.pdf

1. Reconstruct Lemma 1. Check spanning by the binary choices, the independence criterion for repeated lists, the dimensions after a generic hyperplane quotient, and uniqueness after quotienting by P. Look for a characteristic-two or small-dimension exception.
2. Attack Lemma 2. The original tight blocks can merge modulo Z. Does attainable boundary spanning suffice for the mixed terms? Check every case of the collapse of Z to a line, the order of extension and projection, and descent to the binary field. Try the five-gate input in identities.py.
3. In Lemma 3 and Section 7 check that each local restriction is valid on every local solution and linear in the mask. Deleting the last gate must recover an identity on the whole earlier graph. Check this after repeated splits and with unused directions in the ambient space.
4. Verify the pointwise rank budget (10) for multiple overlapping blocks. Can several contractions claim the same dimension incorrectly? Check the dimension subtraction and both stopping cases. Confirm the conditional probability for a sum of two iid masks, including singular laws.
5. Check redundant-signal elimination, especially the direction of change in the deficiency. Derive the field and APN corollaries and all small cases independently. For Theorem 3 separately attack the selection, coordinate changes and causal simulation of the second task. Try to force a dependency on a future coordinate.
6. Replay the scripts and design at least one independent falsification test with a negative control. Separate failures of tempting shortcuts from a failure of the actual claim. Distinguish finite evidence from a proof.
7. Check prior work for an equivalent or stronger statement with unrestricted nonlinear reuse and any number of quadratic outputs. Distinguish a lower bound in a restricted model and a theorem about just two outputs.

## Batch · Batch.pdf

Give one assessment assuming Mean (11) and its representative criterion and a second covering those inputs.

1. Attack the linear map in Batch page 3. Verify that setting selected Y coordinates in terms of X and earlier signals leaves a chronological circuit. Check that lifting an independent selection together with the 2s kernel forms never uses more than two forms of an original gate. Test redundant signals and the case in which a direct choice is feasible only after changing the formal coordinates.
2. On page 4 distinguish projecting onto a set of jobs from taking all masks supported on that set. Verify the invariant after repeated removals and the rounding in singleton and larger minimal groups.
3. On page 5 reconstruct the mark identities and the accounting. Try to force an earlier bypassed gate to be needed as an operand later. Check that the temporary elimination in Lemma 1 is never substituted into the actual scan and that the proof works for unbounded batch sizes.
4. Verify the square-free consequence and its uniform error term. Check the length-seven example. Look for an earlier equivalent theorem, being careful about the distinction between bilinear or one-layer circuits and arbitrary XOR–AND circuits.
5. Run the tests and try a separate independent check. Report the first unsupported implication with page and line, even if all finite checks pass. Give separate judgments of correctness, priority and significance. Do not infer equality of optima from additivity of a lower bound.


## Pivot · Field.pdf

Start with the proof on pages 2–4. Use the supplementary evidence after forming an initial view. Both inputs to an AND may depend on earlier ANDs.

1. **Conditioning.** For fixed input, is the error vector really uniform before conditioning? Recover the atom at zero after conditioning and check the factor in (1). Track the extra factor of $2^n$ in (4).
2. **Equation (3).** Prove or refute the claim that one fixed set of reverse pivots works for every choice of labels. Does the last nonzero coordinate survive when nonlinear signals have arbitrary fan-out? Identify exactly which marginal is used in (5).
3. **Short proof.** Recompute the coefficient estimates and the two margins in (8). Does padding preserve exact success? Give a separate verdict on $3.0118$ before considering the refinement.
4. **Pages 5–6.** Check Fourier positivity of the new weight, positivity of all ratios before taking logs, convergence under integer rounding, the Cauchy threshold, and both branches at the transition. Compare the tangent argument with [the alternate calculation](Pivot-crosscheck.pdf). Both depend on (5).
5. **Partial success.** Can a low-rank readout avoid the conclusion? Check the rank completion and the gap between 3.031 and 3.0311. Success means all bits on the same input.
6. **Finite example.** Recompute the 571-bit exclusion without using the asymptotic coefficient. Separate the ratio at 1,718 from the control at 1,719.
7. **Applications.** Verify the Walsh normalisation on page 8. Check the zero input, the exceptional frequency and the characteristic-two statement of the external estimate in the inversion example.
