# AgentRSI data guide

[Overview](README.md) · [中文概览](README.zh.md) · [Research homepage](https://fangnster.pages.dev/research/agent-rsi/)

Ning Fang · Simulation results published 16 December 2026

Each experiment used 1,536 simulated facility coverage environments. Every CSV row describes a condition or comparison. These summaries let you check the arithmetic and redraw the figures. Repeating the simulations or estimating the intervals from scratch would require individual runs, which are outside this release.

## 282 · Fixed feedback budget

[Group means](experiments/282/budget.csv) match the [published CSV](https://fangnster.pages.dev/figures/budget.csv). The score is mean normalized cost saved per million inputs against a common starting point. Higher is better. Trials used 7,680 units per history, leaving 46,080 − 2 × 7,680 = 30,720 for formal learning.

[Contrasts](experiments/282/contrasts.csv) transcribe the two comparisons and simultaneous 95% intervals in the [original note](https://fangnster.pages.dev/notes/agent-rsi-feedback-budget/). Subtract the comparator from the trial selection group.

| Comparison | Difference in mean scores | Simultaneous 95% interval |
|---|---:|---:|
| Trial selection vs. keeping the winner without a trial | 0.10634 − 0.30516 = −0.19882 | [−0.22457, −0.17409] |
| Trial selection vs. ignoring the trial at equal cost | 0.10634 − 0.10465 = +0.00169 | [−0.00036, +0.00456] |

Only the second row holds the number of formal learning examples fixed. Intervals come from paired resampling with adjustment within each comparison family.

## 283 · Retention of an earlier advantage

[Teaching conditions](experiments/283/transfer.csv) match the [published CSV](https://fangnster.pages.dev/figures/transfer.csv). [Changed environments](experiments/283/environments.csv) transcribe the other two conditions reported in the [original note](https://fangnster.pages.dev/notes/agent-rsi-transfer/). The figure focuses on teaching changes within the original environment.

The three numeric columns give the estimated retention percentage and its simultaneous 95% lower and upper limits. The original condition defines 100%, so its interval cells are empty. Zero means parity with random inheritance. Negative values indicate a reversal. Values above 100% are possible.

For fresh examples and noise, divide the saving over random inheritance by the reference saving. Using the rounded published values gives 100 × 0.001222 / 0.014435 ≈ **8.5%**. The denominator is a difference in cost savings. This percentage does not measure task accuracy.

The four retention intervals use 50,000 resamples of 768 environment pairs, with adjustment for multiple comparisons. The interval for fresh examples includes zero, and a separate sampling check did not reproduce the direction of the drop from the noise-only condition.

## 数据口径

两轮模拟各有 1,536 个环境。主表与网站发布的 CSV 一致，另外两张表整理自对应的公开研究笔记。汇总值可以用来核算差值、比例和重画图表。逐次模拟记录未公开，无法仅靠汇总表重算区间或重跑实验。

- **282** 的分数是每百万次输入节省的归一化成本，越高越好。差值表按试学后选择组减去对照组计算。第二行两组的正式学习预算相同。
- **283** 的保留比例以原选择相对随机继承的优势为分母。原始条件定义为 100%，区间留空。0% 表示与随机继承持平，负数表示优势反转。更换环境的两组另列在单独的表里。
