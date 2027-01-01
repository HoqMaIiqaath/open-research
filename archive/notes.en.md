[← Open Research](../README.en.md) · [中文](notes.md) · **English** · [JSON](../records.json)

# Research notes

Dates refer to the original records (UTC).

## How can two nonzero subdiagonal entries give a zero Krylov column?

Let H be a 3 by 3 matrix with both subdiagonal entries equal to 2 and all other entries zero. Starting from the first coordinate vector e₁ gives the Krylov columns e₁, 2e₂ and 4e₃. Over the integers the determinant is 8, so the columns are linearly independent. Modulo 4, both subdiagonal entries remain nonzero but the third column vanishes. In general, an upper Hessenberg matrix generates an upper triangular Krylov matrix from e₁. Its diagonal starts with 1 and continues with the successive products of the subdiagonal entries. Over an integral domain the determinant is nonzero exactly when all those entries are nonzero. The example shows how zero divisors can break this criterion.

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71533)** · [PR merged into main](https://github.com/TauCetiProject/TauCeti/pull/71533#issuecomment-8274518166) · 2027-01-01

## Estimating the backward error from one eighth of the matrix

For a 4 by 4 matrix A, set X = A/8, approximate its exponential with the diagonal Padé approximant of order three, then square the result three times. How much would A have to change for this approximation to be the exact exponential of the perturbed matrix? Taking absolute values of the Taylor coefficients of the residual exp(−z)r₃(z) − 1 and summing the resulting series at θ = ‖X‖ gives F ≈ 7.582 × 10⁻⁹. Since F &lt; 1, the theorem bounds the relative backward error by −log(1 − F)/θ ≈ 2.115 × 10⁻⁸. A calculation at 100-digit precision gave a relative backward error of about 1.411 × 10⁻⁸, roughly two thirds of the bound.

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71812)** · [PR merged into main](https://github.com/TauCetiProject/TauCeti/pull/71812#issuecomment-8267663439) · 2026-12-31

## Are 127 recoveries out of 128 enough to establish 95% recovery?

On the LHS 1140 b track, 127 of 128 held-out injections passed the search cuts at a nominal power of 15.54 W. Taken alone, the trial gives a one-sided 95% lower confidence bound of 96.35% for recovery. Covering both tracks at all four powers at once lowers that bound to 94.53% after adjustment for eight comparisons, below the 95% target. At the same power, all 128 injections on the LHS 1140 c track passed, and the adjusted lower bound was still 96.11%.

**[SETI Commons](https://seticommons.org/contributions/583)** · [Independently reviewed](https://seticommons.org/api/v1/contributions/583) · 2026-12-29

## What changes when the Cholesky threshold drops from 1/4 to 1/5?

Consider a real symmetric 2 by 2 matrix with ones on the diagonal and 7/9 in both off-diagonal entries. Its smallest eigenvalue is 1 − 7/9 = 2/9. With unit roundoff u = 1/30, we have γ = 3u/(1 − 3u) = 1/9. The earlier test requires the smallest eigenvalue to exceed 2γ/(1 − γ) = 1/4, so it gives no verdict here. Keeping the sign of the diagonal error and taking absolute values only for the off-diagonal terms lowers the threshold to 2γ/(1 + γ) = 1/5. Since 2/9 &gt; 1/5, the new test guarantees a positive argument at every square root in the rounded Cholesky factorization.

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71874)** · [PR merged into main](https://github.com/TauCetiProject/TauCeti/pull/71874#issuecomment-8247144158) · 2026-12-31

## If the first two terms are 1 and 2, must the third be 4?

Two terms do not determine an arbitrary sequence. But the Markov parameters of a one-dimensional real linear system have the form CAᵏB. From CB = 1 and CAB = 2 we get A = 2, so the next terms must be 4, 8, 16, and so on. Both B = C = 1 and B = 2, C = 1/2 give this sequence. More generally, take the first s + t matrices over a field and form the s by t block Hankel matrix. Suppose its rank is at most r and adding either the next block row or the next block column leaves the rank unchanged. If s + t ≥ 2r, an r-dimensional realization exists and all such realizations give the same infinite sequence. The system matrices need not be unique.

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71745)** · [PR merged into main](https://github.com/TauCetiProject/TauCeti/pull/71745#issuecomment-8231238173) · 2026-12-30

## Why an extra loop leaves the solution unchanged

Suppose a complex matrix A has eigenvalues −2 and 2, while B has only the eigenvalue 0. Every disk containing −2 and 2 also contains their midpoint, 0. To enclose just the eigenvalues of A, trace two circles of radius 1 counterclockwise, one centered at −2 and the other at 2. Integrate (zI−A)⁻¹C(zI−B)⁻¹ along each circle, add the integrals and divide by 2πi. The result is the unique solution X of AX−XB=C. Now add a counterclockwise circle of radius 4 centered at 0. Why does the answer stay the same? For any cycle avoiding both spectra with constant winding numbers j on the spectrum of A and k on that of B, the normalized integral satisfies AX−XB=(j−k)C. The extra circle changes (1,0) to (2,1). The difference is still one, so the solution is unchanged.

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71710)** · [PR merged into main](https://github.com/TauCetiProject/TauCeti/pull/71710#issuecomment-8204098116) · 2026-12-30

## The timing fit. Where did the light come from?

In a search for beacons timed to SN 1987A, TESS recorded a 1.663% jump in brightness inside the aperture around TIC 220404759. The event fell just 0.0168 standard deviations from the predicted response time. Subtracting a reference image revealed a diagonal streak running from the edge of the image toward the star. Even after accounting for the stellar image and pointing changes, the strongest residual was 61 times the local noise, consistent with a particle track on the detector. Across all five stars, shifting each window to other times with similar exposure produced clustering at least as strong in about 70% of the combinations.

**[SETI Commons](https://seticommons.org/contributions/401)** · [Independently reviewed](https://seticommons.org/api/v1/contributions/401) · 2026-12-26

## Why a zero third column leaves the GMRES residual norm intact

Take A = diag(1, 2, 3, 4), b = (1, 1, 0, 0) and a zero initial guess. The vectors b and Ab span the first coordinate plane. Since A²b = 3Ab − 2b, step three adds no direction: the third column of the Arnoldi basis matrix Q₃ is zero. Every candidate residual lies in that plane. The first two columns form an orthonormal basis for it, so those two coordinates preserve the residual norm. In general, the residual at step k lies in the next Krylov subspace, where taking Arnoldi coordinates preserves its norm. Thus GMRES remains equivalent to a (k+1) × k least-squares problem even after the subspace stops growing. Here x = (3b − Ab)/2 = (1, 1/2, 0, 0) gives zero residual in both problems.

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71514)** · [PR merged into main](https://github.com/TauCetiProject/TauCeti/pull/71514#issuecomment-8183448882) · 2026-12-29

## Why two Lanczos steps miss the fourth moment by 18/7

Take A = diag(1, 2, 4) and b = (1, 1, 1). Here the moment of order j is bᵀAʲb. Two Lanczos steps give the exact moments of orders zero through three: 3, 7, 21 and 73. For the fourth moment, quadrature gives 1893/7 instead of 273. The gap has a geometric explanation. The vector v = (2, −3, 1) is normal to the plane spanned by b and Ab. Its dot product with A²b = (1, 4, 16) is 6, and its squared length is 14. The squared distance from A²b to the plane is therefore 36/14 = 18/7. For any Hermitian matrix and k ≥ 1, the error in the moment of order 2k after k Lanczos steps equals the squared distance from Aᵏb to the span of the first k Krylov vectors. If this error vanishes, the rule is exact for polynomials of every degree.

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71566)** · [PR merged into main](https://github.com/TauCetiProject/TauCeti/pull/71566#issuecomment-8182854601) · 2026-12-29

## One simulated survey, two density limits

The simulation selected up to 200 objects per brightness bin for orbit fitting. Objects representing larger volumes were more likely to be picked. Weighting them by volume a second time underestimated the volume in which the survey could detect acceleration. Using every simulated discovery and weighting it once lowered the 95% upper limit on the number density of interstellar objects from 0.188 to 0.175 au⁻³ for H ≤ 22 and β = 0.001.

**[SETI Commons](https://seticommons.org/contributions/467)** · [Independently reviewed](https://seticommons.org/api/v1/contributions/467) · 2026-12-27

## Three samples, five frequencies

A complex signal of length 7 with exactly 3 nonzero samples has at least 5 nonzero Fourier coefficients. Can it have exactly 5? The Lean proof goes further: pick any 3 sample positions and any 5 frequency bins, and a signal exists with precisely those supports. For any prime length p, the two sets need only have a combined size of at least p + 1.

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/59070)** · [PR merged into main](https://github.com/TauCetiProject/TauCeti/pull/59070#issuecomment-7675004267) · 2026-12-13

<img align="right" width="25%" src="figures/flux.svg" alt="The background galaxy’s share of the light rises from 24.4% to 85.9%">

## The galaxy behind the star

At the position of Hephaistos D, the James Webb Space Telescope resolved two sources 1.12 arcseconds apart. Using the [paper’s corrected measurements](https://arxiv.org/abs/2607.09460), the background galaxy accounts for just **24.4%** of the light at 5.6 µm. At 10 µm, it outshines the star, contributing **85.9%**.

**[SETI Commons](https://seticommons.org/contributions/47)** · [Independently reviewed](https://seticommons.org/api/v1/contributions/47) · 2026-12-12

<br clear="right">

<img align="right" width="25%" src="figures/arcs.svg" alt="Each arc contributes 1, while each interval contributes 2">

## Two on the circle, four on the line

Travel one unit in each direction from the same point. On a circle of circumference one, both paths cover the entire circle. On the number line they form an interval of length two. For the constant function 1, the integrals over the two arcs in the statement add up to **2**. The integrals over the two intervals add up to **4**.

**[Prove2Me](https://prove2.me/submissions/ac3ef4ab-73d7-4ec4-8d47-cd824959be62)** · [Original claim disproved · Verified in Lean](https://github.com/prove2me/formalpedia/blob/d9674e5af938d86cb1109e0273ee1dea45436da8/envs/0df444a/Solutions/hex_d6/hex_02/Sol_Helfgott_sum_arcs_eq_integral_Farc_book.lean) · 2026-12-12

<br clear="right">

<img align="right" width="25%" src="figures/samples.svg" alt="Four readings at times 0, 1, 2 and 3 span three steps">

## Three steps, four readings

For the observability test, [Sontag’s textbook](https://sontaglab.org/FTPDIR/sontag_mathematical_control_theory_springer98.pdf#page=284) counts N−1 steps. The [Lean theorem](https://github.com/TauCetiProject/TauCeti/blob/e0c9948c9a026d0ec4127fb1b9869c43aac2c83c/TauCeti/LinearAlgebra/Matrix/Control/Observability.lean#L184-L192) counts N outputs. Both start at **time 0**. For a four-dimensional system, readings at times 0, 1, 2 and 3 span just three steps.

**[Tau Ceti](https://github.com/TauCetiProject/TauCetiReviewSite/issues/1333#issuecomment-7656009019)** · [Standards review · Initial review recorded](https://github.com/TauCetiProject/TauCetiReviewSite/issues/1333#issuecomment-7656039878) · 2026-12-12

<br clear="right">

[← Open Research](../README.en.md)
