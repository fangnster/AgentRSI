# AgentRSI data guide

[Overview](README.md) · [中文概览](README.zh.md) · [Research homepage](https://fangnster.pages.dev/research/agent-rsi/)

Ning Fang · Simulation notes published 16 and 18 December 2026

Experiments 282–285 each used 1,536 simulated facility coverage environments. Experiment 296 revisits two historical simulation batches. Every CSV row describes a condition or comparison. These summaries let you check the arithmetic and redraw the figures. Repeating the simulations or estimating the intervals from scratch would require individual runs, which are outside this release.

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

## 284–285 · Teaching at equal budgets

[Teaching contrasts](experiments/284-285/teaching.csv) match the [website CSV](https://fangnster.pages.dev/figures/teaching.csv). The chart shows three of the nine comparisons from experiment 284. Subtract the mean learner score under generation two from that under generation three. Units are normalized cost saved per million inputs. The limits are simultaneous 95% intervals across all nine comparisons. Experiment 285 is reported separately in the text. Its count of 15 refers to primary comparisons, not independent replications.

## 296 · Matched and transfer performance

[Changes in mean savings](experiments/296/tradeoff.csv) match the [website CSV](https://fangnster.pages.dev/figures/tradeoff.csv). Each row compares replacement with no replacement for one teacher type, environment and batch. Units are normalized cost saved per million inputs. The 6,912 matched and 2,304 transfer cases include cases without a swap. A and B are historical batches. Values are rounded to six decimals. To check whether the recursive group gained more on transfer, subtract the fixed group’s change from its change within each batch. The estimates are −0.004178 in A and +0.002297 in B.

## 数据口径

第 282 至 285 轮各有 1,536 个模拟环境。第 296 轮使用两批历史模拟。图表主表与网站发布的 CSV 一致。汇总值可以用来核算差值、比例和重画图表。逐次模拟记录未公开，无法仅靠汇总表重算区间或重跑实验。

- **282** 的分数是每百万次输入节省的归一化成本，越高越好。差值表按试学后选择组减去对照组计算。第二行两组的正式学习预算相同。
- **283** 的保留比例以原选择相对随机继承的优势为分母。原始条件定义为 100%，区间留空。0% 表示与随机继承持平，负数表示优势反转。更换环境的两组另列在单独的表里。
- **284–285** 的图只画第 284 轮中第三代减第二代的三项差值，区间对九项比较统一校正。第 285 轮的 15 项主要比较另见正文。两轮结果不能合并计数。
- **296** 按批次、环境和教师类型分别计算换题后减去换题前的平均得分差。原环境 6,912 场、迁移 2,304 场，均包含未触发换题的场次。迁移时，递归组增量减去固定组增量，甲批为 −0.004178，乙批为 +0.002297。两张图都以每百万输入节省的归一化成本为单位。
