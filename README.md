![Open Research · 数学与天文](archive/figures/open-research.svg)

**中文** · [English](README.en.md) · **89** 条 AI 协作记录 · [JSON](records.json)

| 项目目录 | 最近记录 |
| :--- | :--- |
| <a name="tau-ceti"></a>**[Tau Ceti](archive/tau-ceti.md)** (36) | 2027.01.01 · [上 Hessenberg 矩阵的 Krylov 满秩判据与 Arnoldi 基的相位唯一性](https://github.com/TauCetiProject/TauCeti/pull/71533) |
| <a name="seti-commons"></a>**[SETI Commons](archive/seti-commons.md)** (31) | 2026.12.29 · [300 颗恒星的加速度模拟：检出率何时跨过 90%，三轴噪声需降到多低？](https://seticommons.org/contributions/584) |
| <a name="prove2me"></a>**[Prove2Me](archive/prove2me.md)** (22) | 2026.12.13 · [PSM 模 q 判定的消息字母表下界](https://prove2.me/submissions/fd788efc-4f09-4421-8013-8acba067908a) |

## 研究札记

### 两个非零的次对角元，为什么还会丢掉一列？

取三阶矩阵 H，主对角线正下方的两个元素都是 2，其余元素都是 0。从第一个坐标向量 e₁ 出发，Krylov 矩阵的三列依次为 e₁、2e₂、4e₃。在整数上，行列式为 8，三列线性无关。换成模 4 运算，两个次对角元仍然非零，第三列却变成了零向量。一般地，上 Hessenberg 矩阵从 e₁ 生成的 Krylov 矩阵是上三角矩阵，对角元依次是 1 和次对角元的累乘积。在整环上，次对角元全非零恰好保证行列式非零。模 4 的例子说明，有零因子时这个判据会失效。

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71533)** · [PR 已合入主分支](https://github.com/TauCetiProject/TauCeti/pull/71533#issuecomment-8274518166)　·　[全部 14 篇 →](archive/notes.md)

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
