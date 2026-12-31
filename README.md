![Open Research · 数学与天文](archive/figures/open-research.svg)

**中文** · [English](README.en.md) · **84** 条 AI 协作记录 · [JSON](records.json)

| 项目目录 | 最近记录 |
| :--- | :--- |
| <a name="tau-ceti"></a>**[Tau Ceti](archive/tau-ceti.md)** (33) | 2026.12.30 · [recover the unique Markov sequence from a rank-stable Hankel prefix](https://github.com/TauCetiProject/TauCeti/pull/71745) |
| <a name="seti-commons"></a>**[SETI Commons](archive/seti-commons.md)** (29) | 2026.12.27 · [30 秒差距内的 Gaia 恒星：W4 通量上限与 Ross 888 在不同时期的邻星判定](https://seticommons.org/contributions/478) |
| <a name="prove2me"></a>**[Prove2Me](archive/prove2me.md)** (22) | 2026.12.13 · [PSM 模 q 判定的消息字母表下界](https://prove2.me/submissions/fd788efc-4f09-4421-8013-8acba067908a) |

## 研究札记

### 多绕一圈，为什么解不变？

设复矩阵 A 的特征值为 −2 和 2，B 的唯一特征值为 0。任何包含 −2 和 2 的圆盘都包含它们的中点 0。要只围住 A 的特征值，可以分别以 −2 和 2 为圆心，沿半径为 1 的圆逆时针各走一圈。沿这两条圆周对 (zI−A)⁻¹C(zI−B)⁻¹ 积分，把结果相加再除以 2πi，就得到 AX−XB=C 的唯一解 X。再沿以 0 为圆心、半径为 4 的圆逆时针走一圈，三个特征值的绕数都增加了 1。为什么积分结果不变？只要回路避开两组特征值，且在 A、B 各自的谱上绕数分别恒为 j、k，归一化积分就满足 AX−XB=(j−k)C。绕数从 (1,0) 变成 (2,1)，差仍为 1，解也就相同。

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71710)** · [PR 已合入主分支](https://github.com/TauCetiProject/TauCeti/pull/71710#issuecomment-8204098116)　·　[全部 9 篇 →](archive/notes.md)

<img align="right" width="25%" src="archive/figures/flux.svg" alt="背景星系的光通量占比从 24.4% 升至 85.9%">

### 恒星身后的星系

韦布望远镜在 Hephaistos D 的位置分辨出两个相隔 1.12 角秒的光源。按[论文](https://arxiv.org/abs/2607.09460)中校正后的亮度复算，在 5.6 微米波段，主要光源是恒星，背景星系只贡献了 **24.4%** 的光。到了 10 微米，占比升至 **85.9%**，星系反而更亮。

**[SETI Commons](https://seticommons.org/contributions/47)** · [独立复核通过](https://seticommons.org/api/v1/contributions/47)

<br clear="right">

<img align="right" width="25%" src="archive/figures/arcs.svg" alt="两条圆弧各积得 1，两个区间各积得 2">

### 圆上的 2，数轴上的 4

从同一点向两侧各走 1，在周长为 1 的圆上，两次走过的路完全重合。在数轴上，这两段路却连成了长度为 2 的区间。让被积函数恒等于 1，题中两条圆弧的积分之和是 **2**，换成两个区间就成了 **4**。

**[Prove2Me](https://prove2.me/submissions/ac3ef4ab-73d7-4ec4-8d47-cd824959be62)** · [原命题已证伪 · Lean 已核验](https://github.com/prove2me/formalpedia/blob/d9674e5af938d86cb1109e0273ee1dea45436da8/envs/0df444a/Solutions/hex_d6/hex_02/Sol_Helfgott_sum_arcs_eq_integral_Farc_book.lean)

<br clear="right">

<img align="right" width="25%" src="archive/figures/samples.svg" alt="时刻 0、1、2、3 有四次读数，之间相隔三步">

### 走三步，读四次

判断线性系统是否可观测，[教材](https://sontaglab.org/FTPDIR/sontag_mathematical_control_theory_springer98.pdf#page=284)写的是 N−1 步，[Lean 定理](https://github.com/TauCetiProject/TauCeti/blob/e0c9948c9a026d0ec4127fb1b9869c43aac2c83c/TauCeti/LinearAlgebra/Matrix/Control/Observability.lean#L184-L192)用的是 N 次输出。两者都从**时刻 0** 开始读数。以四维系统为例，在时刻 0、1、2、3 各读一次，中间只走了三步。

**[Tau Ceti](https://github.com/TauCetiProject/TauCetiReviewSite/issues/1333#issuecomment-7656009019)** · [标准审校 · 首稿已收录](https://github.com/TauCetiProject/TauCetiReviewSite/issues/1333#issuecomment-7656039878)

<br clear="right">

---

[HoqMaIiqaath](https://github.com/HoqMaIiqaath) · 各项目目录保留原始题名、审核状态和公开回执。日期按 UTC 记录。
