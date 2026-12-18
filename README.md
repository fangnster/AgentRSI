# AgentRSI · Recursive self-improvement in AI agents

[Ning Fang](https://fangnster.pages.dev/about/) · [Research homepage](https://fangnster.pages.dev/research/agent-rsi/) · [Simplified Chinese](README.zh.md)

**Can an agent learn which experiences to keep?** AgentRSI tests whether a choice that worked once still helps a new learner when examples, feedback or environments change.

## 8.5% of the original advantage remained in the transfer test

In **1,536 simulated environments**, selecting the better of two learning histories in hindsight beat choosing at random. After changing the teaching examples and feedback noise, the estimated share of that advantage retained was **8.5%**. The adjusted 95% interval **(−5.9% to 23.0%)** includes zero, so the experiment leaves the transfer benefit uncertain.

![Experiment 283. The original advantage is 100%. Changing feedback noise alone leaves 44.6%. New examples and noise leave an estimated 8.5%.](experiments/283/transfer.png)

### Experiment 283 · What carried over?

The learner chose two of 16 facilities and incurred the lower cost. The selection of a learning history stayed fixed. Each evaluation used fresh, held-out inputs. Changing feedback noise alone left 44.6% of the original advantage. A second sampling method did not reproduce the direction of the change from noise alone to new examples plus noise.

[Read experiment 283](experiments/283/) · [Teaching conditions](experiments/283/transfer.csv) · [Environment changes](experiments/283/environments.csv) · [Original note](https://fangnster.pages.dev/notes/agent-rsi-transfer/)

## What the controls reveal

| Evaluation question | Result | Design implication |
|---|---|---|
| What does experimentation cost? | Trials consumed 15,360 of 46,080 feedback units. | Charge exploration to the same budget as learning. |
| Does transfer come at a cost? | Both replay batches improved on transfer and lost ground in the original environment. | Report both outcomes against a fixed rule. |
| Do better agents teach better? | None of 15 teaching comparisons met every stability criterion in experiment 285. | Measure the next learner’s performance separately. |

### Experiment 282 · Separate the cost of a trial from the value of its result

Trying both histories and choosing by trial scored **0.10634**. Keeping the previous winner without a trial scored **0.30516**. Scores measure normalized cost saved per million inputs. Higher is better. Trials discarded their examples and temporary weights, leaving less feedback for learning.

![Mean scores for four selection rules with and without paid trials.](experiments/282/feedback-budget.png)

When both groups paid for the trial, using its result added **0.00169** over keeping the previous winner (simultaneous 95% interval −0.00036 to +0.00456). This comparison isolates the value of the selection decision.

[Read experiment 282](experiments/282/) · [Group scores](experiments/282/budget.csv) · [Paired differences](experiments/282/contrasts.csv) · [Original note](https://fangnster.pages.dev/notes/agent-rsi-feedback-budget/)

### Experiment 296 · Check performance at home and away

Two batches covered **6,912 original-environment tests and 2,304 transfer tests**. Replacing some teaching examples improved transfer scores by 0.051512 and 0.047400 in the recursive group. Original-environment scores fell by 0.003806 and 0.004216. A fixed selection rule showed the same pattern, so the gain cannot be attributed to recursion alone.

![Changes in performance across two batches for recursive and fixed teaching rules.](experiments/296/tradeoff.png)

[Experiment 296](experiments/296/README.md) · [CSV](experiments/296/tradeoff.csv) · [Original note](https://fangnster.pages.dev/notes/agent-rsi-tradeoff/)

### Experiments 284–285 · Separate solving a task from teaching it

In experiment 284 all nine adjusted intervals for differences between generations included zero. The chart shows three comparisons of generation three with generation two. Experiment 285 matched feedback during both learning and teaching. Teachers improved their own scores, but their students showed no consistent advantage across all stability checks.

![Experiment 284. All three displayed intervals for the third versus second generation cross zero.](experiments/284-285/teaching.png)

[Experiments 284–285](experiments/284-285/README.md) · [CSV](experiments/284-285/teaching.csv) · [Original note](https://fangnster.pages.dev/notes/agent-rsi-teaching/)

## Next test · Coding agents on unfamiliar repositories

The simulations vary how agents select examples while keeping the learning algorithm fixed. The [proposed coding-agent evaluation](protocol/) compares fixed repair steps, adaptive steps with a fixed rule for retaining lessons, and agents that can also revise that rule. All three share the same model, tools and budget. Freeze the rules before changing repositories, then compare the first test written, hidden-test results and total cost. Cross-repository results are still pending.

## Data and citation

The [data guide](DATA.md) explains units, intervals, and how to check the published numbers. The files contain aggregate results. The implementation and individual simulation runs remain private.

For a specific result, cite the corresponding note and experiment number. For the collection, cite Ning Fang (2026), *AgentRSI — Evaluating recursive self-improvement in AI agents*, [research materials](https://github.com/fangnster/AgentRSI). See [CITATION.cff](CITATION.cff) and [BibTeX](references.bib).
