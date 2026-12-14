# References and comparison with earlier work

## Pivot

1. Joan Boyar and Magnus Gausdal Find, [Multiplicative Complexity of Vector Valued Boolean Functions](https://arxiv.org/abs/1407.6169v3). See the [model on page 4](https://arxiv.org/pdf/1407.6169#page=4) and Corollaries 1–2 on pages 9–10. Their quadratic circuits use products of affine input forms. The coefficients 2.32 and 3.52 concern that restricted model. Here both operands may reuse nonlinear signals.
2. Moritz Winger, [A Proof of Weil’s Bound on General Character Sums](https://people.math.ethz.ch/~pinkri/Theses/2020-Bachelor-Moritz-Winger.pdf#page=19), Theorem 5.1 and the discussion for even fields on pages 20–21. Only the inversion example invokes the classical Kloosterman sum bound. Both coefficients in that invocation are nonzero. The zero frequency is handled separately.

## Earlier bounds

[Field v0.3](https://github.com/breadslightlystale/binary-field-multiplication/releases/tag/v0.3) gives the earlier finite comparisons and the quadratic pair argument. It remains available at its own tag, including its [references](https://github.com/breadslightlystale/binary-field-multiplication/blob/v0.3/CITATIONS.md). The companion paper [Mean](Mean.pdf) uses a separate argument. No step of Pivot assumes its validity.

[MF-147](https://slopdealer.com/research/papers/mf-147/) states a bound of $\lceil 5n/2\rceil-2$ for unrestricted field multiplication. This is an attributed online claim. No result here relies on that claim. An unreduced binary polynomial product and a product in a binary field have different output maps.

This comparison does not establish priority. Earlier arguments in the same model are especially welcome.

## Mean and Batch

- Yuki Obuchi, [one-sided circuits for quadratic pairs](https://github.com/ObuchiYuki/small-open-problems/blob/fcb8223634a64f4a623b0662ed2768268830c3c7/problems/one-sided-circuits-quadratic-pairs/README.md). The comparison concerns a restricted setting. Mean supplies its own proof.
- [Three, Section 7](https://github.com/breadslightlystale/binary-matrix-multiplication/releases/tag/v0.2) motivated scanning output positions. Batch proves the scan it uses. No matrix multiplication rank assumption enters.
- The [single-product argument](Field.pdf) and its [analytic cross-check](Pivot-crosscheck.pdf) are included in this release. Batch uses Mean, equation (11).
