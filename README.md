# AND lower bounds for multiplication in binary fields

**AI-generated research draft for independent review · Field v0.3 · 13 December 2026**

[Paper](Field.pdf) · [One-page summary](Field-summary.pdf) · [LaTeX and BibTeX](Field-source.zip) · [Reproducible checks](Field-supplement.zip)

[Referee brief](Field-referee.md) · [Adversarial review](Field-review.md) · [References](CITATIONS.md) · [Release notes](RELEASE-v0.3.md)

How many two-input AND gates are necessary to multiply two elements of $\mathbb F_{2^n}$? XOR, constants and copying are free. Either operand of an AND may depend on the outputs of any earlier gates. The circuit must return all $n$ bits of the field product in a binary basis.

Theorem B gives the following lower bound for this unrestricted Boolean model.

$$
L(\mathrm{mult}_n)\ge
\max_{1\le d\le n}\left(n-d+\left\lceil\frac{17n}{9}(1-2^{-d})\right\rceil\right)
=\frac{26}{9}n-O(\log n).
$$

At degree 571 this requires **at least 1,639 AND gates**. The exact minimum remains open. The table gives necessary gate counts, with $n$ bits in each input.

| $n$ | 128 | 163 | 233 | 283 | 409 | 571 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Lower bound | 361 | 462 | 664 | 808 | 1,172 | 1,639 |

## How the proof works

Every nonzero combination of the output bits has polar rank $2n$. For a quadratic function $q$, its polar is the bilinear form $q(x+y)+q(x)+q(y)+q(0)$. Theorem A bounds the average polar rank of quadratic readouts of any $g$-AND circuit by $18g/17$, including the zero mask. Intermediate gates may have higher degree.

The proof first examines executions with all gate values zero. It then turns on the last gate in a group and tracks the effect on later gates. This second step accounts for directions shared by different groups. Cancelling a suffix of gates while keeping $d$ independent output combinations gives the displayed bound.

## Other consequences

- A quadratic almost perfect nonlinear map on an odd number $m\ge3$ of bits requires at least $35m/18-O(\log m)$ AND gates. Equation (4) gives the finite bound with $R=m-1$.
- For two quadratic outputs $F$ and an arbitrary Boolean task $G$ returned separately on disjoint inputs, Theorem C gives $L(F,G)=L_1(F)+L(G)$. Here $L_1$ counts products of affine forms of the original inputs. The case with no companion addresses a statement of Mirwald and Schnorr. See the [scope of that comparison](CITATIONS.md).
- Summing $j$ independent products in $\mathbb F_4$ into **one two-bit answer** costs exactly $3j$ extra ANDs. The proof leaves open the structure of every optimal circuit.

This single paper combines the lower-bound work in *Pairs*, *Shift* and *Field lower bound*. Field v0.3 is self-contained. The circuit constructions and the separate question about mixing inputs in optimal circuits are outside this draft.

## Independent review

For a fresh reading, start with the [referee brief](Field-referee.md) and [paper](Field.pdf). The two proofs of Lemma 2 are on pages 4 and 5. The arguments most specific to the new bound are on pages 6–11. The [review](Field-review.md) records the project’s attempts to break the arguments, examples where shortcuts fail and a summary of the separate AI review.

To reproduce the checks, extract [the supplement](Field-supplement.zip) and run the following commands in its folder. Use Python 3.10 or newer with assertions enabled. No additional Python packages are required.

~~~sh
sha256sum -c SHA256SUMS
sh verify.sh
~~~

On macOS use `shasum -a 256 -c SHA256SUMS`. The [source archive](Field-source.zip) has its own build instructions. The top-level [manifest](SHA256SUMS) covers every other distributed file in this directory. Both inner archives have their own manifests. Finite tests are supplementary to the proofs.

## Questions and corrections

Use this repository's **Issues** tab for objections, counterexamples, earlier work and reproducibility reports. Please give the version, page or equation, and first disputed inference. For a failed computation, include the command and software versions.

## Research and review

ChatGPT 6.3 Astra carried out the research and writing. Claude Opus 5.5 contributed review only. It reviewed the earlier drafts and Field v0.3, checked the Section 3 induction proof of Lemma 2 line by line and ran independent computational tests.

The human coordinator organised the work without independently verifying the mathematics. Both assessments were made by AI systems. The paper awaits specialist review and has no formal proof certificate.

This independent project is not an OpenAI publication. Model names imply no endorsement.

## Reuse

The original paper, summary, documentation, code and verification data are dedicated to the public domain under [CC0 1.0 Universal](LICENSE), to the extent permitted by law. Commercial use, modification and redistribution are welcome without permission or attribution. Third-party works, dependencies and embedded fonts retain their own terms.
