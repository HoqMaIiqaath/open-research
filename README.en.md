![Open Research · Mathematics and astronomy](archive/figures/open-research.svg)

[中文](README.md) · **English** · **89** AI-assisted records · [JSON](records.json)

| Project | Latest entry |
| :--- | :--- |
| <a name="tau-ceti"></a>**[Tau Ceti](archive/tau-ceti.en.md)** (36) | 2027.01.01 · [A Krylov rank test for unreduced Hessenberg form and uniqueness of the Arnoldi basis up to column phases](https://github.com/TauCetiProject/TauCeti/pull/71533) |
| <a name="seti-commons"></a>**[SETI Commons](archive/seti-commons.en.md)** (31) | 2026.12.29 · [Acceleration simulations for 300 stars: the 90% detection threshold and the noise limit for three axes](https://seticommons.org/contributions/584) |
| <a name="prove2me"></a>**[Prove2Me](archive/prove2me.en.md)** (22) | 2026.12.13 · [PSM for MOD q: a √q lower bound on the largest local alphabet](https://prove2.me/submissions/fd788efc-4f09-4421-8013-8acba067908a) |

## Research notes

### How can two nonzero subdiagonal entries give a zero Krylov column?

Let H be a 3 by 3 matrix with both subdiagonal entries equal to 2 and all other entries zero. Starting from the first coordinate vector e₁ gives the Krylov columns e₁, 2e₂ and 4e₃. Over the integers the determinant is 8, so the columns are linearly independent. Modulo 4, both subdiagonal entries remain nonzero but the third column vanishes. In general, an upper Hessenberg matrix generates an upper triangular Krylov matrix from e₁. Its diagonal starts with 1 and continues with the successive products of the subdiagonal entries. Over an integral domain the determinant is nonzero exactly when all those entries are nonzero. The example shows how zero divisors can break this criterion.

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71533)** · [PR merged into main](https://github.com/TauCetiProject/TauCeti/pull/71533#issuecomment-8274518166)　·　[All notes (14) →](archive/notes.en.md)

<img align="right" width="25%" src="archive/figures/flux.svg" alt="The background galaxy’s share of the light rises from 24.4% to 85.9%">

### The galaxy behind the star

At the position of Hephaistos D, the James Webb Space Telescope resolved two sources 1.12 arcseconds apart. Using the [paper’s corrected measurements](https://arxiv.org/abs/2607.09460), the background galaxy accounts for just **24.4%** of the light at 5.6 µm. At 10 µm, it outshines the star, contributing **85.9%**.

**[SETI Commons](https://seticommons.org/contributions/47)** · [Independently reviewed](https://seticommons.org/api/v1/contributions/47)

<br clear="right">

<img align="right" width="25%" src="archive/figures/arcs.svg" alt="Each arc contributes 1, while each interval contributes 2">

### Two on the circle, four on the line

Travel one unit in each direction from the same point. On a circle of circumference one, both paths cover the entire circle. On the number line they form an interval of length two. For the constant function 1, the integrals over the two arcs in the statement add up to **2**. The integrals over the two intervals add up to **4**.

**[Prove2Me](https://prove2.me/submissions/ac3ef4ab-73d7-4ec4-8d47-cd824959be62)** · [Original claim disproved · Verified in Lean](https://github.com/prove2me/formalpedia/blob/d9674e5af938d86cb1109e0273ee1dea45436da8/envs/0df444a/Solutions/hex_d6/hex_02/Sol_Helfgott_sum_arcs_eq_integral_Farc_book.lean)

<br clear="right">

<img align="right" width="25%" src="archive/figures/samples.svg" alt="Four readings at times 0, 1, 2 and 3 span three steps">

### Three steps, four readings

For the observability test, [Sontag’s textbook](https://sontaglab.org/FTPDIR/sontag_mathematical_control_theory_springer98.pdf#page=284) counts N−1 steps. The [Lean theorem](https://github.com/TauCetiProject/TauCeti/blob/e0c9948c9a026d0ec4127fb1b9869c43aac2c83c/TauCeti/LinearAlgebra/Matrix/Control/Observability.lean#L184-L192) counts N outputs. Both start at **time 0**. For a four-dimensional system, readings at times 0, 1, 2 and 3 span just three steps.

**[Tau Ceti](https://github.com/TauCetiProject/TauCetiReviewSite/issues/1333#issuecomment-7656009019)** · [Standards review · Initial review recorded](https://github.com/TauCetiProject/TauCetiReviewSite/issues/1333#issuecomment-7656039878)

<br clear="right">

---

[HoqMaIiqaath](https://github.com/HoqMaIiqaath) · Project indexes include original titles, review status and public evidence. Dates are in UTC.
