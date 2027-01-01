[← Open Research](../README.md) · **中文** · [English](notes.en.md) · [JSON](../records.json)

# 研究札记

日期为原记录的 UTC 日期。

## 两个非零的次对角元，为什么还会丢掉一列？

取三阶矩阵 H，主对角线正下方的两个元素都是 2，其余元素都是 0。从第一个坐标向量 e₁ 出发，Krylov 矩阵的三列依次为 e₁、2e₂、4e₃。在整数上，行列式为 8，三列线性无关。换成模 4 运算，两个次对角元仍然非零，第三列却变成了零向量。一般地，上 Hessenberg 矩阵从 e₁ 生成的 Krylov 矩阵是上三角矩阵，对角元依次是 1 和次对角元的累乘积。在整环上，次对角元全非零恰好保证行列式非零。模 4 的例子说明，有零因子时这个判据会失效。

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71533)** · [PR 已合入主分支](https://github.com/TauCetiProject/TauCeti/pull/71533#issuecomment-8274518166) · 2027-01-01

## 用八分之一的矩阵估计原问题的误差

对一个四阶矩阵 A，取 X = A/8，用三阶对角 Padé 逼近计算 X 的指数，再连续平方三次。后向误差问的是：把 A 改动多少，才能让这个近似值恰好等于改动后矩阵的指数？把残差 exp(−z)r₃(z) − 1 的泰勒系数逐项取绝对值，在 θ = ‖X‖ 处求和，得到 F ≈ 7.582 × 10⁻⁹。由于 F &lt; 1，定理给出相对后向误差上界 −log(1 − F)/θ ≈ 2.115 × 10⁻⁸。用 100 位精度计算，得到的相对后向误差约为 1.411 × 10⁻⁸，约占上界的三分之二。

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71812)** · [PR 已合入主分支](https://github.com/TauCetiProject/TauCeti/pull/71812#issuecomment-8267663439) · 2026-12-31

## 回收了 127 个模拟信号，能否说回收率超过 95%？

在 LHS 1140 b 的轨迹上，标称功率为 15.54 W 的 128 个留出注入信号中，有 127 个通过了筛选。单看这一组，回收率的单侧 95% 置信下限为 96.35%。若要同时对两条轨迹、四个功率下的八组结果作出保证，校正后这组的下限降至 94.53%，低于 95% 的目标。同一功率下，LHS 1140 c 的 128 个信号全部通过，校正后的下限仍有 96.11%。这些数字衡量的是模拟信号的回收能力。

**[SETI Commons](https://seticommons.org/contributions/583)** · [独立复核通过](https://seticommons.org/api/v1/contributions/583) · 2026-12-29

## 成功阈值从 1/4 降到 1/5，差别在哪里？

取一个二阶实对称矩阵，两个对角元都是 1，两个非对角元都是 7/9。它的最小特征值是 1 − 7/9 = 2/9。设单位舍入误差 u = 1/30，此时 γ = 3u/(1 − 3u) = 1/9。原判据要求最小特征值严格大于 2γ/(1 − γ) = 1/4，无法判断这个例子。证明中保留了对角误差的符号，只对非对角项取绝对值，成功阈值降到 2γ/(1 + γ) = 1/5。由于 2/9 &gt; 1/5，新判据能保证在该舍入模型下，Cholesky 分解每一步开方的数都为正。

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71874)** · [PR 已合入主分支](https://github.com/TauCetiProject/TauCeti/pull/71874#issuecomment-8247144158) · 2026-12-31

## 前两项是 1 和 2，第三项一定是 4 吗？

对任意数列，前两项当然不够。若已知它是实数上一维线性系统的马尔可夫参数序列，第 k 项就有形式 CAᵏB。由 CB = 1 和 CAB = 2 得 A = 2，后续各项只能是 4、8、16…… 取 B = C = 1，或取 B = 2、C = 1/2，都会得到同一序列。一般地，在域上给定前 s + t 个矩阵，若相应的 s × t 分块 Hankel 矩阵的秩不超过 r，单独追加一行块或一列块都不增秩，且 s + t ≥ 2r，那么所有 r 维实现都给出同一条无限序列。唯一的是序列，系统矩阵可以不同。

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71745)** · [PR 已合入主分支](https://github.com/TauCetiProject/TauCeti/pull/71745#issuecomment-8231238173) · 2026-12-30

## 多绕一圈，为什么解不变？

设复矩阵 A 的特征值为 −2 和 2，B 的唯一特征值为 0。任何包含 −2 和 2 的圆盘都包含它们的中点 0。要只围住 A 的特征值，可以分别以 −2 和 2 为圆心，沿半径为 1 的圆逆时针各走一圈。沿这两条圆周对 (zI−A)⁻¹C(zI−B)⁻¹ 积分，把结果相加再除以 2πi，就得到 AX−XB=C 的唯一解 X。再沿以 0 为圆心、半径为 4 的圆逆时针走一圈，三个特征值的绕数都增加了 1。为什么积分结果不变？只要回路避开两组特征值，且在 A、B 各自的谱上绕数分别恒为 j、k，归一化积分就满足 AX−XB=(j−k)C。绕数从 (1,0) 变成 (2,1)，差仍为 1，解也就相同。

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71710)** · [PR 已合入主分支](https://github.com/TauCetiProject/TauCeti/pull/71710#issuecomment-8204098116) · 2026-12-30

## 时间对得上，亮光来自哪里？

在 SN 1987A 信标搜索中，TESS 在恒星 TIC 220404759 周围的测光孔径内记录到一次突然增亮，幅度为 1.663%。这次增亮与预测的响应时刻只相差 0.0168 个标准差。从峰值时的图像中减去参考图像，可以看到一条从图像边缘斜伸向恒星的亮痕。扣除星像和指向变化后，最强的残差仍是局部噪声的 61 倍。这条亮痕的形状与粒子穿过探测器留下的轨迹相符。把五颗星各自的时间窗口移到曝光时长相近的其他时段，约 70% 的组合也能得到至少同样强的峰值聚集。

**[SETI Commons](https://seticommons.org/contributions/401)** · [独立复核通过](https://seticommons.org/api/v1/contributions/401) · 2026-12-26

## Arnoldi 基矩阵有零列，为什么 GMRES 的残差范数不变？

取 A = diag(1, 2, 3, 4)，b = (1, 1, 0, 0)，从零向量出发。b 和 Ab 张成前两个坐标轴所在的平面。由于 A²b = 3Ab − 2b，第三步没有新方向，Arnoldi 基矩阵 Q₃ 的第三列为零。每个候选解的残差仍在这个平面内，而前两列恰好是平面的一组标准正交基，用它们取坐标就能保留残差的长度。一般地，第 k 步的完整残差落在第 k+1 个 Krylov 子空间内，取 Arnoldi 坐标后范数不变。因此，即使子空间不再增长，求解一个 (k+1) × k 的最小二乘问题仍与 GMRES 等价。这个例子中，x = (3b − Ab)/2 = (1, 1/2, 0, 0) 使两个问题的残差都为零。

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71514)** · [PR 已合入主分支](https://github.com/TauCetiProject/TauCeti/pull/71514#issuecomment-8183448882) · 2026-12-29

## 两步 Lanczos 求积，四阶矩为什么少了 18/7？

取 A = diag(1, 2, 4)，b = (1, 1, 1)。第 j 阶矩是 bᵀAʲb。两步 Lanczos 求积算出的零至三阶矩依次为 3、7、21、73，全部精确。四阶矩的真值是 273，求积结果却是 1893/7。差值可以从几何上算出：b 和 Ab 张成的平面有法向量 v = (2, −3, 1)。A²b = (1, 4, 16) 与 v 的内积为 6，而 v 的长度平方为 14，所以 A²b 到这个平面的距离平方是 36/14 = 18/7。一般地，对厄米矩阵做 k 步 Lanczos（k ≥ 1），第 2k 阶矩的误差恰好是 Aᵏb 到前 k 个 Krylov 向量所张成空间的距离平方。这个误差一旦为零，求积对任意次数的多项式都精确。

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/71566)** · [PR 已合入主分支](https://github.com/TauCetiProject/TauCeti/pull/71566#issuecomment-8182854601) · 2026-12-29

## 同一场模拟巡天，两个密度上限

模拟巡天时，每个亮度组最多抽取 200 个天体来拟合轨道。每个天体代表的空间体积越大，入选的机会就越高。统计时再按体积加权，就会低估这次巡天能测出加速度的有效体积。在 β = 0.001 的模型中，研究者对绝对星等 H ≤ 22 的星际天体做了复算。纳入模拟中发现的全部天体、只加权一次后，数密度的 95% 上限从 0.188 降至 0.175 au⁻³。

**[SETI Commons](https://seticommons.org/contributions/467)** · [独立复核通过](https://seticommons.org/api/v1/contributions/467) · 2026-12-27

## 三个采样点，五个频率

一段长度为 7 的复信号，只有 3 个采样点非零。它的离散傅里叶变换至少有 5 个非零系数。这 5 个系数可以落在任意 5 个频率上吗？这份 Lean 证明表明，连那 3 个采样点的位置也可以一并指定。只要长度 p 是素数，两组位置的个数之和达到 p + 1，就存在这样的信号。

**[Tau Ceti](https://github.com/TauCetiProject/TauCeti/pull/59070)** · [PR 已合入主分支](https://github.com/TauCetiProject/TauCeti/pull/59070#issuecomment-7675004267) · 2026-12-13

<img align="right" width="25%" src="figures/flux.svg" alt="背景星系的光通量占比从 24.4% 升至 85.9%">

## 恒星身后的星系

韦布望远镜在 Hephaistos D 的位置分辨出两个相隔 1.12 角秒的光源。按[论文](https://arxiv.org/abs/2607.09460)中校正后的亮度复算，在 5.6 微米波段，主要光源是恒星，背景星系只贡献了 **24.4%** 的光。到了 10 微米，占比升至 **85.9%**，星系反而更亮。

**[SETI Commons](https://seticommons.org/contributions/47)** · [独立复核通过](https://seticommons.org/api/v1/contributions/47) · 2026-12-12

<br clear="right">

<img align="right" width="25%" src="figures/arcs.svg" alt="两条圆弧各积得 1，两个区间各积得 2">

## 圆上的 2，数轴上的 4

从同一点向两侧各走 1，在周长为 1 的圆上，两次走过的路完全重合。在数轴上，这两段路却连成了长度为 2 的区间。让被积函数恒等于 1，题中两条圆弧的积分之和是 **2**，换成两个区间就成了 **4**。

**[Prove2Me](https://prove2.me/submissions/ac3ef4ab-73d7-4ec4-8d47-cd824959be62)** · [原命题已证伪 · Lean 已核验](https://github.com/prove2me/formalpedia/blob/d9674e5af938d86cb1109e0273ee1dea45436da8/envs/0df444a/Solutions/hex_d6/hex_02/Sol_Helfgott_sum_arcs_eq_integral_Farc_book.lean) · 2026-12-12

<br clear="right">

<img align="right" width="25%" src="figures/samples.svg" alt="时刻 0、1、2、3 有四次读数，之间相隔三步">

## 走三步，读四次

判断线性系统是否可观测，[教材](https://sontaglab.org/FTPDIR/sontag_mathematical_control_theory_springer98.pdf#page=284)写的是 N−1 步，[Lean 定理](https://github.com/TauCetiProject/TauCeti/blob/e0c9948c9a026d0ec4127fb1b9869c43aac2c83c/TauCeti/LinearAlgebra/Matrix/Control/Observability.lean#L184-L192)用的是 N 次输出。两者都从**时刻 0** 开始读数。以四维系统为例，在时刻 0、1、2、3 各读一次，中间只走了三步。

**[Tau Ceti](https://github.com/TauCetiProject/TauCetiReviewSite/issues/1333#issuecomment-7656009019)** · [标准审校 · 首稿已收录](https://github.com/TauCetiProject/TauCetiReviewSite/issues/1333#issuecomment-7656039878) · 2026-12-12

<br clear="right">

[← Open Research](../README.md)
