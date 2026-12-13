# References and scope of comparison

References 1–3 follow Section 13 of the [paper](Field.pdf). A BibTeX file is included in [the source](Field-source.zip). No external result on circuit lower bounds is assumed in the proof.

## 1. Quadratic pairs

Roland Mirwald and Claus-Peter Schnorr, [The multiplicative complexity of quadratic Boolean forms](https://doi.org/10.1016/0304-3975(92)90235-8), *Theoretical Computer Science* **102** (1992), 307–328. [Bibliographic record](https://dblp.org/rec/journals/tcs/MirwaldS92.html).

The equality between unrestricted and level-one cost for a pair was already stated in Theorem 4.6. The present paper gives its own argument and treats a separately reported arbitrary task on disjoint inputs. The theorem numbering and description of the disputed proof step follow Obuchi. We have not independently adjudicated the original proof. The distinct maximum assertion in Theorem 4.5 is outside our claims.

## 2. Scope of the earlier proof and one-sided circuits

Yuki Obuchi, [Small Results in Circuit Complexity and Tensor Rank](https://github.com/ObuchiYuki/small-open-problems). Obuchi lists [Zenodo DOI 10.5281/zenodo.24781429](https://doi.org/10.5281/zenodo.24781429) for the research notes. The earlier project notes recorded [commit fcb8223](https://github.com/ObuchiYuki/small-open-problems/tree/fcb8223634a64f4a623b0662ed2768268830c3c7). The comparison below retains that snapshot so that subsequent changes can be distinguished.

- [Pair theorem discussion](https://github.com/ObuchiYuki/small-open-problems/blob/fcb8223634a64f4a623b0662ed2768268830c3c7/problems/mirwald-schnorr-pairs-theorems/README.md#L29-L40). The concern is the scope of a substitution argument for Theorem 4.6. A gap in a proof by itself would leave its conclusion undecided.
- [One-sided circuits](https://github.com/ObuchiYuki/small-open-problems/blob/fcb8223634a64f4a623b0662ed2768268830c3c7/problems/one-sided-circuits-quadratic-pairs/README.md#L18-L38). This gives a stronger mean-rank estimate in a restricted circuit model. The examples in Section 12 concern the two bits of an accumulated answer. Reporting every intermediate field product separately would change the task.
- [Larger output lists](https://github.com/ObuchiYuki/small-open-problems/blob/fcb8223634a64f4a623b0662ed2768268830c3c7/problems/quadratic-maps-and-count-below-one-level/README.md#L47-L50). Choosing common products separately for each pair need not give one list of products that works simultaneously for all outputs.

## 3. Larger coefficients in restricted models

Joan Boyar and Magnus Gausdal Find, [Multiplicative Complexity of Vector Valued Boolean Functions](https://arxiv.org/abs/1407.6169v3), arXiv:1407.6169v3. See the [model on page 4](https://arxiv.org/pdf/1407.6169#page=4) and [Corollary 2 on page 10](https://arxiv.org/pdf/1407.6169#page=10).

For vectorial bent functions on $2n$ inputs with $n$ outputs, their quadratic-circuit result gives more than $3.52n$ ANDs for large $n$. The model restricts each product to affine functions of the input. Here the output functions are quadratic, while internal signals may reach higher degree before cancellation. Consequently the larger restricted bound cannot be applied directly.

## Additional comparison in the unrestricted model

Slop Dealer Research, [Basis-free lower bound on the multiplicative complexity of GF(2^k) multiplication](https://slopdealer.com/research/papers/mf-147/), online record MF-147, accessed 13 December 2026. The record states $\lceil 5k/2\rceil-2$ for multiplication in a binary field in the unrestricted XOR–AND model. We retain this public claim here for context. We have not verified its argument or established its review status. The paper does not rely on it.

## Nearby problems

- [Unrestricted Boolean multiplicative complexity of four-term binary polynomial multiplication](https://arxiv.org/abs/2608.30238) concerns the entire unreduced polynomial product. The output in (2) is the field product after reduction.
- The project on [binary matrix multiplication](https://github.com/breadslightlystale/binary-matrix-multiplication) asks about different maps. No matrix multiplication theorem is required here.
- The structural use of generic hyperplanes is related to Dilworth truncation. For background see [Raz and Wigderson, *Subspace arrangements, graph rigidity and derandomization through submodular optimization*](https://www.math.ias.edu/~avi/PUBLICATIONS/RazWi2019.pdf). Section 4 supplies the argument needed over characteristic two, including specialisation along a single irreducible equation.

This is a targeted comparison. It cannot establish priority. Reports of a stronger result in the same circuit model or an earlier proof are welcome.
