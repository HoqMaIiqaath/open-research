![Open Research · Mathematics and astronomy](archive/figures/open-research.svg)

[中文](README.md) · **English** · **87** AI-assisted records · [JSON](records.json)

| Project | Latest entry |
| :--- | :--- |
| <a name="tau-ceti"></a>**[Tau Ceti](archive/tau-ceti.en.md)** (34) | 2026.12.31 · [Success and failure criteria for rounded Cholesky factorization with a lower success threshold](https://github.com/TauCetiProject/TauCeti/pull/71874) |
| <a name="seti-commons"></a>**[SETI Commons](archive/seti-commons.en.md)** (31) | 2026.12.29 · [Replicating the 300-star acceleration tests: a borderline detection crossing and an ideal noise requirement from the likelihood ratio](https://seticommons.org/contributions/584) |
| <a name="prove2me"></a>**[Prove2Me](archive/prove2me.en.md)** (22) | 2026.12.13 · [PSM for MOD q: a √q lower bound on the largest local alphabet](https://prove2.me/submissions/fd788efc-4f09-4421-8013-8acba067908a) |

## Research notes

### What changes when the Cholesky threshold drops from 1/4 to 1/5?

Consider a real symmetric 2 by 2 matrix with ones on the diagonal and 7/9 in both off-diagonal entries. Its smallest eigenvalue is 1 − 7/9 = 2/9. With unit roundoff u = 1/30, we have γ = 3u/(1 − 3u) = 1/9. The earlier test requires the smallest eigenvalue to exceed 2γ/(1 − γ) = 1/4, so it gives no verdict here. Keeping the sign of the diagonal error and taking absolute values only for the off-diagonal terms lowers the threshold to 2γ/(1 + γ) = 1/5. Since 2/9 &gt; 1/5, the new test guarantees a positive argument at every square root in the rounded Cholesky factorization.

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71874)** · [PR merged into main](https://github.com/TauCetiProject/TauCeti/pull/71874#issuecomment-8247144158)　·　[All notes (11) →](archive/notes.en.md)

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
