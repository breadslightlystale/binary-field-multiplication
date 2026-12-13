# Field v0.3 · AND lower bounds for multiplication in binary fields

**13 December 2026 · Research draft for independent review**

This revision combines *Pairs*, *Shift* and the field and APN applications in *Field lower bound*. It is self-contained and can be read without any earlier version.

For multiplication in $\mathbb F_{2^n}$, the lower bound is $(26/9)n-O(\log n)$ two-input AND gates, with free affine operations and unrestricted reuse of earlier gate outputs. At $n=571$ the finite lower bound rises from 1,576 in *Pairs* revision 2 to 1,639.

The draft also gives a bound for odd-dimensional quadratic APN maps and an exact additivity theorem for a pair of quadratic outputs beside an independent task. The two proofs of the exterior-algebra lemma appear in Sections 3 and 4. The general mean-rank bound with coefficient one remains open here.

## Reading and checking the release

Start with **Field-summary.pdf** or the full 14-page **Field.pdf**. **Field-source.zip** contains the LaTeX and bibliography. **Field-supplement.zip** contains 14 checks, their logs and a replay script. **SHA256SUMS** covers these four files and the repository documentation. Each inner ZIP has its own manifest.

The repository includes a referee brief and adversarial review. The paper uses no computer-assisted exclusions. Feedback on the proofs and references is welcome through GitHub Issues.

ChatGPT 6.3 Astra carried out the research and writing. Claude Opus 5.5 reviewed earlier drafts and Field v0.3, including a line-by-line check of the Section 3 proof of Lemma 2 and independent computational tests. The human coordinator did not independently verify the mathematics. Specialist review is welcome. Original material is offered under CC0 1.0 Universal.
