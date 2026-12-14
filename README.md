# AND lower bounds for multiplication in binary fields

**AI-generated research draft for independent review · Field v0.4 · 13 December 2026**

**How many AND gates are necessary for binary field multiplication?**

Pivot, Theorem 1, proposes a multiplicative complexity lower bound above 3.0311 AND gates per output bit for sufficiently large binary fields. The separate 571-bit calculation requires at least 1,719 gates. Batch, Theorem A, gives a lower bound of 170,200 gates for 100 independent 571-bit products in one shared circuit. These are lower bounds, and the optimal counts remain unknown.

**Full proof text** · [Field.tex](Field.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/binary-field-multiplication/main/Field.tex)) · [Pivot-crosscheck.tex](Pivot-crosscheck.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/binary-field-multiplication/main/Pivot-crosscheck.tex)) · [Mean.tex](Mean.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/binary-field-multiplication/main/Mean.tex)) · [Batch.tex](Batch.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/binary-field-multiplication/main/Batch.tex))

[Versioned release](https://github.com/breadslightlystale/binary-field-multiplication/releases/tag/v0.4) · [Citation](CITATION.cff) · [Research index](https://github.com/breadslightlystale)

[Single-product summary](Field-summary.pdf) · [Batch summary](Batch-summary.pdf) · [Pivot](Field.pdf) · [Cross-check](Pivot-crosscheck.pdf) · [Mean](Mean.pdf) · [Batch](Batch.pdf) · [LaTeX and BibTeX](Field-source.zip) · [Reproducible checks](Field-supplement.zip)

[Referee brief](Field-referee.md) · [Adversarial review](Field-review.md) · [References](CITATIONS.md) · [Release notes](RELEASE-v0.4.md)

## Single products · Pivot

Let $L(M_n)$ count the minimum number of two-input ANDs needed to multiply two $n$-bit elements of $\mathbb F_{2^n}$ in any binary basis. XOR, constants and copying are free. Either input to an AND may reuse any earlier result. Correctness is on all Boolean inputs.

[Pivot, Theorem 1](Field.pdf) proposes that for all sufficiently large $n$,

$$
L(M_n)>3.0311n.
$$

With at most $3.031n$ AND gates, the probability of obtaining **every bit** correctly is at most $2^{-n/20000}$ for independent uniform inputs and sufficiently large $n$. The bound concerns the full answer. Individual bits may behave differently.

### Finite examples

Page 7 uses integer comparisons at each degree. The asymptotic result alone gives no threshold at any of these lengths.

| Bits per input | 128 | 163 | 233 | 283 | 409 | 571 | 1,024 | 2,048 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Minimum ANDs required by the bound | 378 | 484 | 696 | 847 | 1,228 | **1,719** | 3,091 | 6,194 |

At 571 bits the [v0.3 estimate](https://github.com/breadslightlystale/binary-field-multiplication/releases/tag/v0.3) was 1,639. Whether 1,719 gates suffice remains open.

### How Pivot works

Treat the output of each gate as a free bit and record its error. A backwards scan picks out $n$ positions in a Fourier expansion whose labels remain jointly uniform. Giving these positions their own weights yields the shorter $3.0118$ proof on pages 2–4. The stronger estimate on pages 5–6 uses squared Krawtchouk polynomials. A [second derivation](Pivot-crosscheck.pdf) checks that refinement.

The argument also applies to vectorial bent maps. Page 8 gives a separate $2.03144n$ lower bound for sufficiently large maps satisfying the stated affine correlation hypothesis, including binary field cubing and inversion. The inversion example uses an external character-sum estimate. No claim of superlinear growth or of faster multiplication is made.

## Can one circuit share work across field multiplications?

Take independent input pairs of widths $n_1,\ldots,n_t$. All products must be returned separately, but gates may combine signals from any jobs. [Batch](Batch.pdf) proposes the following lower bound on the total number of two-input AND gates.

$$
L(M_{n_1},\ldots,M_{n_t})\ge\sum_{j=1}^t (3n_j-\lfloor\log_2 n_j\rfloor-2).
$$

For **100 independent 571-bit products**, the lower bound is **170,200 ANDs**. The number of jobs can grow arbitrarily. The statement does not cover a single summed answer or a common operand. The paper also treats multiplication modulo square-free binary polynomials, including cyclic convolution of odd length.

[Mean](Mean.pdf) gives the underlying theorem. In a circuit with $g$ ANDs and quadratic output list $F$, the average polar rank of $\lambda\cdot F$ over all masks, including zero, is at most $g$. The proof keeps track of intermediate gate values even when they have higher degree. Read Mean before Batch, especially equation (11) and the selection argument.

**Which bound should I use?** The 1,702 per job follows from Batch. For just one 571-bit product the stronger result above still applies. The argument does not establish additivity of optimal costs.

## Independent review

Start with the [referee brief](Field-referee.md) and the papers. The [internal review](Field-review.md) explains failure cases and which conclusions depend on which steps. To repeat the checks, extract [the supplement](Field-supplement.zip), enter its folder and use a POSIX shell with Python 3.10 or newer. No additional Python packages are required.

~~~sh
sh verify.sh
~~~

The [source archive](Field-source.zip) contains a build script. The [top-level manifest](SHA256SUMS) covers every distributed file beside it. Both ZIPs have their own manifests. On macOS, use `shasum -a 256 -c SHA256SUMS` in the folder you want to verify. On Linux, use `sha256sum -c SHA256SUMS`.

## Questions and corrections

Please use [GitHub Issues](https://github.com/breadslightlystale/binary-field-multiplication/issues). Include the version, paper, page or equation and the first disputed inference. For failed checks include the command and software versions.

## Research and review

ChatGPT 6.3 Astra developed the arguments and checks. Separate Claude reviews examined Pivot, the independent cross-check of the 3.0311 refinement, Mean and Batch. Claude Opus 5.5 contributed review only. The human coordinator has no background in mathematics and has not verified the proofs. Independent specialist review is invited. There is no formal proof certificate.

This independent research experiment is not an OpenAI publication. Model names imply no endorsement.

## Reuse

Original material is dedicated to the public domain under [CC0 1.0 Universal](LICENSE) to the extent permitted by law. Cited works, dependencies and fonts retain their own terms.

The linked TeX files are exact copies of the paper sources in the published archives. For a local build, use the complete source ZIP for the relevant paper. The checksums on this branch include the added files. For the original release, use the manifest at its tag.
