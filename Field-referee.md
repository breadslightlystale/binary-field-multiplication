# Referee brief · Field v0.3

Please start with [the paper](Field.pdf) alone. The [source](Field-source.zip) is available for checking formulas. Read the project review and test logs after forming an initial judgement.

The circuit is Boolean. An AND can read earlier gates on **both** sides, all affine operations are free, correctness is on the binary cube and only the specified readouts must have degree at most two. A proof for a restricted circuit class would leave the main question open.

## First priority · Lemma 2

1. **Section 2, page 3.** Prove or refute the isolation claim (7) when three or more spans have collective dependencies. Check the representative criterion with repeated sets, including sublists taking only some copies.
2. **Section 3, page 4.** Determine whether (8) holds for the full space of bivectors. Check why one choice from each pair spans the required exterior power within a tight block. In the hyperplane induction, check the dimension after the quotient for every subfamily. Are the components obtained with different hyperplanes actually the same elements before quotienting? Identify the precise role of (6) versus (7).
3. **Section 4, page 5.** Read the second proof separately. Does the transcendence-degree count work for a relation over an extension field? Can a denominator remain after reducing at an irreducible polynomial when individual representative lines become dependent? Check characteristic two, including inseparable irreducibles. State whether each proof works on its own.

## Second priority · From shifted tests to Theorem A

4. **Sections 5–6, pages 6–7.** Try to break separation when projection combines several tight blocks. Follow the outside lift through the retraction and track any mixed term. Check the simultaneous shift construction for coefficient descent and linearity as the mask varies. For Lemma 5 try to produce a shifted response on the full family that fails on the shortened one despite the shorter unlifted identity.
5. **Sections 8–9, pages 9–10.** Allow arbitrarily interleaved discarded gates. Check the meaning of the prescribed signals, the effect of translating the active slice, and the mixed column after projection. Verify (12) in the original space. Then check the pairing on the chosen section. Can a choice depend on the output mask?
6. **Sections 7 and 10, pages 8 and 11.** Test whether (13) really supplies the shortened hypothesis, including when the local block has one gate. Check that the conditional masks used in (10) form a linear space with uniform distribution. Derive the increment bound when the overlap vector is nonzero but outside the block's own charged space. Recompute the small matrix cases and the transition at block size 17.

## Separate conclusions

7. **Section 1, page 2.** Reconstruct the prefix cancellation and integer ceilings. Check the APN radical count, the role of odd dimension, and the rank of every nonzero mask for the field product.
8. **Sections 11–12, pages 12–13.** Decide whether choosing an earliest maximum selection justifies all substitutions for an arbitrary companion. Check that setting the companion inputs to zero preserves the direct forms used in (15). Test the product sharing step in the simultaneously nonsingular case. Keep the cost equality separate from statements about how individual optima are wired.
9. **Section 13, page 14.** Flag any earlier result covering the same unrestricted circuit model, inaccurate attribution or confusion between quadratic outputs and one layer of ANDs.

## Requested report

Give a separate verdict for Lemma 2 by each route, Theorem A, both applications of Theorem B and Theorem C. For each objection give the first unsupported inference, a small example if possible, and which conclusions it affects. Distinguish mathematical objections from requests for exposition or literature checks. List any steps left unread. A successful replay alone cannot certify these proofs.
