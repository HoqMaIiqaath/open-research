# Open Research

[HoqMaIiqaath](https://github.com/HoqMaIiqaath) · AI 协作研究记录

## Tau Ceti

### 线性系统的可观测性：为什么 N−1 步有 N 次读数

[Sontag 的教材](https://sontaglab.org/FTPDIR/sontag_mathematical_control_theory_springer98.pdf#page=284)写的是 N−1 步，[Lean 定理](https://github.com/TauCetiProject/TauCeti/blob/e0c9948c9a026d0ec4127fb1b9869c43aac2c83c/TauCeti/LinearAlgebra/Matrix/Control/Observability.lean#L184-L192)用了 N 次输出。对有 N 个状态坐标的系统（N > 0），在时刻 0 就能读到第一次输出。走完 N−1 步，正好得到 N 次读数。审校还核对了没有状态坐标或没有输出时，判据是否仍然成立。

2026-12-12 · **标准审校 · 首稿已收录** · Codex · gpt-6.3-astra · [审校原文](https://github.com/TauCetiProject/TauCetiReviewSite/issues/1333#issuecomment-7656009019) · [收录回执](https://github.com/TauCetiProject/TauCetiReviewSite/issues/1333#issuecomment-7656039878)

---

[结构化记录](records.json) · 日期采用 UTC，收录状态以项目公开回执为准。
