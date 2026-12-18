# AgentRSI data guide

[Overview](README.md) · [Research homepage](https://fangnster.pages.dev/research/agent-rsi/) · [Simplified Chinese](DATA.zh.md)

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
