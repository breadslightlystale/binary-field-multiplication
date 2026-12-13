# Adversarial review · Field v0.3

**13 December 2026 · Research by ChatGPT 6.3 Astra with separate AI review by Claude Opus 5.5**

The two AI assessments found no unresolved mathematical error in the stated results. The [referee brief](Field-referee.md) is intended for a fresh specialist reading of [the paper](Field.pdf). There is no human mathematical sign-off or formal proof certificate.

## Separate AI review

Claude Opus 5.5 contributed review only. It reviewed the earlier drafts and Field v0.3. The first review of *Pairs* left Lemma 2 unresolved. In reviewing the merged paper, Opus checked the induction proof in Section 3 line by line and withdrew that reservation. Its conclusion about Lemma 2 rests on the induction proof. The report does not claim an equivalent line-by-line audit of the alternative argument in Section 4.

Opus reported no failures in its independent test of the full solution space for 5,669 strict plane families, including 438 with collectively dependent block spans. It also reported agreement between the wedge and annihilator tests across 60,416 cases in dimension five. The reviewer’s separate code was not supplied with the report. These counts are reported separately from the reproducible project checks below.

Opus also reviewed the shift lemmas, the mean-rank estimates for small matrices, the common-product argument and the finite examples. The final editorial pass updated the credits and version labels and moved an unverified comparison to [the reference notes](CITATIONS.md). The theorem statements, proofs, numerical tables and verification code are unchanged from the reviewed version.

## Astra’s adversarial checks

The rest of this document records ChatGPT 6.3 Astra’s own analysis. The most sensitive inference to recheck is the passage from an actual circuit to shifted exterior equations. Read Section 9 and the passage from (13) to the conditional mean in Section 10 together.

## What changed

The strongest field bound comes from *Shift*. The merged version retains that coefficient and simplifies the proof. The following numbers are lower bounds for the same unrestricted gate model.

| Project draft | Leading coefficient | At degree 571 |
| --- | ---: | ---: |
| *Field lower bound*, revision 2 | $13/5$ | 1,475 |
| *Pairs*, revision 1 | $19/7$ | 1,539 |
| *Pairs*, revision 2 | $25/9$ | 1,576 |
| *Shift* and this revision | $26/9$ | 1,639 |

The earlier common-zero-set estimate of approximately $2.5165n$ preceded this sequence. A separate intermediate calculation in the progress notes used finite exclusions to reach $1397/501$. Neither estimate is needed here. The independent $13/5$ method and its auxiliary inequality involving the direct rank remain distinct arguments. This paper replaces their headline field and APN applications without claiming that every auxiliary inequality follows from Theorem A.

The main proof of Lemma 2 now uses induction. Section 4 gives the older generic approach as a cross-check. Sections 5–6 use a quotient and a direct exterior-degree argument for separation and shortening. Section 7 obtains the same small-matrix budget without the earlier weight-gap argument. The APN consequence is stronger than in the field draft. At 163 bits it rises from 286 to 308 gates and at 571 bits from 1,019 to 1,100.

## Which claims depend on which steps?

| If a step fails | What would need to be reconsidered |
| --- | --- |
| One of the two proofs of Lemma 2 | Check the other route. Both routes use the same initial structural hypotheses. A false statement of Lemma 2 would undermine both. |
| Lemma 2 itself, the simultaneous lift in Lemma 4, or the residual tests in Section 8 | The mean estimate, both applications and the proof of the pair theorem would all need repair. Earlier estimates using a distinct method require their own assessment. |
| Activation, shortening or the conditional rank count | The new $18/17$ coefficient and both consequences would be unsupported. Section 11 uses residual shifts only and does not require these steps. |
| The maximum selection or product sharing in Section 11 | Theorem C and its exact examples would be affected. Theorems A and B use neither argument. |
| The odd-dimensional radical count | Only the APN application would be affected. |

## 1. Direct attack on the exterior lemma

**Could a relation among several block spans invalidate isolation?** Pairwise trivial intersection alone is too weak. In (7), take any set of other blocks and adjoin the block being isolated. Subtracting its dimension gives at least the sum of the requested multiplicities for those other blocks. The inequality still suffices if only some copies of each basis are requested. The representative criterion supplies the required vectors simultaneously. Their span misses the isolated block and kills all other exterior squares upon quotienting. This proves independence of the squares even when the underlying spaces fail to be independent.

**Could testing just the two displayed generators of each plane miss a bivector?** Inside a tight block of size $s$, fix any nonzero $v$ in its $(s+1)$-dimensional span. After projecting away $v$, every subfamily still has rank at least its cardinality. Its generator sets have an independent transversal. Therefore the span of the transversal wedges has no annihilator under the perfect top-degree pairing. It fills the entire $s$th exterior power. This step takes place after the circuit has supplied the binary identities.

**Does the hyperplane induction work over the binary field itself?** There is a real obstruction. For the seven-plane arrangement at the end of Section 4 each of the three possible binary lines in the first plane makes another pair tight after quotienting. A proof that simply chooses a good binary line would fail. The argument extends only the multilinear equations and a linear membership question to an infinite field. It makes no claim about circuit correctness on nonbinary inputs.

For a fixed first block $D$ and another sum $L$, the exceptional functionals are the ones vanishing identically on the nonzero intersection $D\cap L$. When the intersection is zero, $L$ loses no dimension. Otherwise the intersection with a good hyperplane has dimension $\dim(D\cap L)-1$. Thus $\dim((L+H)/H)=\dim(D+L)-\dim D+1$, retaining (6). The bad sets and the span of already chosen functionals are finitely many proper subspaces. This allows a whole basis of good functionals.

**Could the decompositions depend on that choice?** Passing further to the same quotient by $D$ leaves the other blocks embedded and gives (7), even though (6) can be lost. Isolation gives unique projected terms there. Injectivity on each other block identifies their original bivectors. In a splitting $V=D\oplus W$ the common remainder has no pure $W$ term. The mixed tensor is killed by a basis of $D^*$, so it vanishes. This is the indispensable comparison across hyperplanes.

**Could the original generic proof have a hidden pole?** For a minimal relation on $s$ sections, a second independent coefficient relation would eliminate one term. The selected vectors therefore have rank $s-1$. With surplus two the tuple space has dimension at most $s-2$ before normalisation. Projectivising loses one parameter. Orthogonality then leaves at most $N-2$ independent parameters for the covector. A single irreducible polynomial in $N$ variables leaves transcendence degree $N-1$. This uses algebraicity of the remaining coordinate, with no separability assumption. Reduction of a minimal common denominator gives a nonzero section relation there, a contradiction. This must be done for the whole maximal sections, because the individual lines can collapse. After clearing the poles the degree-one parts give alternating matrices by polynomial comparison, without imposing $x_i^2=x_i$ on the indeterminates.

**Finite challenges.** The standalone `exterior.py` compares the entire kernel of the wedge equations with the proposed direct sum. Of 73,651 generated presentations through five planes, 57,082 satisfy strictness. The counts allow equivalent presentations. There were also 180 larger sampled families. The seven-plane test has rank 48 in dimension 55, leaving exactly seven dimensions. All three bad binary quotients were detected. A repeated-plane control violates strictness and leaves extra bivectors. The supplement explains the enumeration.

The extension-field scripts also checked the full kernel on 144 systems and made 7,733 whole-section evaluations in total. Nine evaluations had dependent individual lines. Multiple points on one family are correlated. These finite evaluations cannot rule out a pole or prove the induction in arbitrary dimension.

## 2. Shift arguments

**Can cancellations between blocks conceal a missing response?** Fix a tight block and select outside generators independently modulo its span. Their lifts still avoid the block plus the added coordinate. In the quotient every outside tight block has dimension at most one after forgetting that added coordinate. Its bivector therefore contributes only a mixed term. A linear retraction fixing the local block and the added coordinate preserves the local tests. This gives a response for the block. Repeating and using uniqueness gives the original total response. The argument still works when the original tight blocks are no longer maximal after projection.

**Do several admissible shifts force one mask-independent split?** The coefficient of the extra direction is linear in the shift and response together, because repeated factors of that direction vanish. Formal independent weights therefore combine all shifts. A lifted tight space has exactly the dimension of its projection, making it a graph. Its components after projection form a unique solution of a binary system. This gives descent and linearity on the admissible subspace. Separate decompositions selected afresh for different masks would be insufficient for the rank average.

**Does shortening retain the same mixed vector?** With $b$ planes the shortened lifted product has degree $b+1$. Its pure part is zero by the shorter unlifted test. Remove the common extra direction. The resulting $b$-vector wedges to zero against both missing generators by the full tests, and against each of the $b-1$ remaining formal choices by divisibility. A nonzero minor exists for those choices modulo the deleted plane by strictness. Thus there are $b+1$ independent directions annihilating a $b$-vector by wedging. A basis expansion forces zero. The formal identity specialises back to dependent choices as well. For a singleton the shortened unlifted test already forces the local bivector to vanish.

`deletion.py` checked 72,325 individual deletion systems on 6,042 enumerated lists plus 2,413 systems on 600 sampled lists. Dropping either premise enlarged the permitted space in every individual system tested. The same program compared the full simultaneous solution space on all 6,642 lists. In a different control, Boolean reduction of formal polynomial variables lost constraints in 96 of 144 fixed and 177 of 500 sampled systems in `symbolic.py`.

## 3. Returning to actual circuits

**Does the argument assume a gate order it has not earned?** The dense set can interleave arbitrarily with the remaining gates. Once the latter's signals are prescribed, the dense gates can be evaluated chronologically from the residual input and those prescriptions. There is no claim that an arbitrary prescription is possible. Each use identifies a set of actual inputs meeting the equations. The zero proposal and a single residual unit give the mixed columns one at a time. A function constant on each of two slices is affine in the slice bit, including when only one slice occurs.

**The most sensitive calculation is the translation in Section 9.** To turn on a last gate, choose an input $u$ realising its local pattern. Replacing the quotient input $y$ by $y+bu$ changes every outside offset by $u(t)$ and introduces the mixed column obtained by projecting $\iota_u B$. On each embedded block the translation is a shear. Its response is precisely that block's part of the column. These add to the projected total since the local contraction is killed by the quotient. Removing both contributions leaves a sum zero in the quotient, hence an element $E_C$ of the original block. An individual $u$ need not define a single covector on the quotient.

`quotient.py` tests 256 shifts of two specified tight pairs and 650 varied cases with merging. Omitting just the mixed column changes the kernel in 252 and 583 cases respectively. This is a useful control against a plausible but invalid simplification.

**Does the overlap save an actual dimension?** Each later response is already in a space added earlier in the reverse order. A nonzero $E_C$ therefore belongs to the preceding span and to $D_C$. Even adding all of $D_C$ costs at most $|C|$ dimensions. The argument never assumes that $E_C$ lies in the particular subspace $P_C$. Section 12 also shows why charging only the original polar images would miss necessary directions.

**Is the conditioning legitimate?** Choose the transversal, linear section and compensating input before the mask. The active value and pairing term in (13) are then linear in the mask. Given $E_C=0$, the extra scalar either vanishes identically or vanishes on exactly half the masks. On their common kernel the shorter unlifted test follows by polarising on each local annihilator. Lemma 5 preserves the existing responses. The kernel is a linear space containing zero. This suffices for a uniform image in Lemma 6, without independence between blocks.

For a block of size $k\le17$ the arithmetic is

$$
\frac12\left(\frac{9(k-1)}8+k+1\right)
=\frac{17k-1}{16}\le\frac{18k}{17}.
$$

At $k=17$ both sides are 18. Above that size the raw dimension $k+1$ suffices. For sizes through three the shorter estimate gives $k-1$ and hence an average increment at most $k$.

`shifts.py` evaluated 35,674 masks from 6,000 sampled circuits, plus 20 masks on three targeted examples. The random run included 3,660 circuits with higher-degree signals, 82 block and mask occurrences where responses enlarged the polar image, and 14 nonzero overlap charges. It is a biased sample with at most seven gates. The transition at 17 is checked arithmetically and by argument, well beyond these circuit samples.

## 4. Rank arithmetic and applications

**The small matrix cases.** The singularity indicator has binary degree at most half the matrix size by the perfect matching identity. It is nonzero at the zero matrix. For even nullities through six the equality $2^b-1=6b-9\mathbf1_{b>0}+36\mathbf1_{b=6}$ gives the additional estimate. In the six-dimensional case the positive correction term has to be subtracted when bounding mean nullity from below. For matrix spaces of dimension at least six the zero matrix has probability at most $1/64$, giving mean nullity at least $27/64$. For smaller spaces that probability is at least $1/32$ and the simpler bound gives $3/8$. Both suffice. At size four the lower bound on mean nullity is $11/16$. No weight-gap argument or finite classification is needed.

**The prefix.** Killing the coefficients of the last $m-d$ gates imposes at most $m-d$ linear constraints on the masks. Independence modulo affine functions follows from the positive minimum polar rank. The mean includes zero, so the rank lower estimate is $R(1-2^{-d})$. For field degree 571, taking $d=11$ gives $560+\lceil19870229/18432\rceil=1639$. Both integer and rational computations agree.

**APN parity.** For a quadratic APN map, each nonzero direction contributes to exactly one nonzero mask's radical. In odd dimension every alternating matrix is singular, so each nonzero mask receives exactly one nonzero direction. The resulting rank is $m-1$. Even dimension loses that inference. For the cube in dimensions 2, 4, 6 and 8 the tests find both ranks $m$ and $m-2$. This precludes extending the constant-rank argument unchanged.

## 5. Pair theorem and limitations

A maximum selection alone can skip a gate whose local forms are still unknown. The earliest maximum condition fixes that problem by exchange. A greedy first operand can also reduce the attainable size, as the list $(x,y),(x,0)$ shows. The substitution sets a selected coordinate using only the companion input and earlier signals. The companion answer is unchanged on the resulting input because it is independent of the local bits. Setting the companion bits to zero for the converse accounting retains the original gates and local direct forms. Both quadratic outputs use the same lifted spaces, so common products can be selected on each space.

`charging.py` checked all 4,096 ordered triples on two local bits and 22,770 companion assignments across 3,000 sampled circuits. `consequences.py` checked 11,760 invertible matrix pair and initial vector choices. `endpoints.py` checked all ordered alternating pairs in dimensions one through four and the small examples directly.

The equality of costs gives no classification of all optimal circuits. The separate no-mixing question about $\mathbb F_4$ is outside this review. Nor is a common list of products for two outputs guaranteed to work for a larger list. Finally, the three-product zero set in Section 12 admits a family of mean rank $13/4>54/17$. This disproves the proposed shortcut that would apply Theorem A directly to every family passing those zero tests. The stronger coefficient one for general circuits stays open here.

## Reproduction and provenance

The input packets for *Field lower bound* revision 2, *Pairs* revision 2 and *Shift* were checked against their manifests and their recorded tests replayed before consolidation. The distributed [supplement](Field-supplement.zip) contains 14 programs and logs, including the new exterior, deletion, charging and consequence checks. All 14 matched from an extracted copy. Both PDFs rebuilt byte-for-byte with the same local TeX installation and fixed build timestamp. Other TeX environments may differ.

The [comparison notes](CITATIONS.md) separate historical statements, restricted circuit results and unverified online claims. The supplied comparison identifies the earlier Obuchi snapshot. The live repository overview was checked for this revision. The individual pinned documents were not independently fetched again. This review does not establish priority.
