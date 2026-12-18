# AgentRSI

**Does a better learning rule help on the next task?**

[Ning Fang](https://fangnster.pages.dev/about/) · [Research homepage](https://fangnster.pages.dev/research/agent-rsi/) · [中文](README.zh.md)

I built AgentRSI to study recursive self-improvement in AI agents. A coding agent can change how it fixes a bug. It can also change how it decides which lessons to keep. I want to know what that second change buys when both agents have the same budget.

I started with a smaller question. Given two learning histories, how should a learner choose which one to inherit? I tested that choice in simulated facility coverage tasks, then asked whether later generations teach better and what it costs to improve transfer. The [coding agent evaluation](protocol/) is a proposed test. Whether the results transfer to unfamiliar codebases remains open.

## 282 · What does a short trial cost?

Each learner received 46,080 units of feedback. Trying both histories used a third of that budget. The trial group scored **0.10634**, compared with **0.30516** for the learner that kept the previous winner and spent the full budget on learning.

![Mean scores for four selection methods. Both groups paying for trials score near 0.105. The two groups skipping trials score near 0.305.](experiments/282/feedback-budget.png)

What if both learners pay for a trial, but only one uses the results? The estimated gain from using the trial results is **+0.00169**. The simultaneous 95% interval spans zero (−0.00036 to +0.00456). This design discarded trial examples and temporary weights.

[Read experiment 282](experiments/282/) · [Group scores](experiments/282/budget.csv) · [Paired differences](experiments/282/contrasts.csv) · [Original note](https://fangnster.pages.dev/notes/agent-rsi-feedback-budget/)

## 283 · What survives a new set of teaching examples?

I chose a history with the benefit of hindsight, then held the choice fixed. I evaluated it on fresh inputs in every condition. With new teaching examples and new feedback noise, the estimated advantage over random inheritance fell to **8.5% of the original advantage**.

![The original advantage is the 100% reference. New feedback noise leaves 44.6%. Fresh teaching examples and noise leave 8.5%, with an interval from −5.9% to 23.0%.](experiments/283/transfer.png)

The interval includes zero. A separate sampling check also failed to reproduce the direction of the change between the last two conditions. I would treat the size of the drop with caution.

[Read experiment 283](experiments/283/) · [Teaching conditions](experiments/283/transfer.csv) · [Environment changes](experiments/283/environments.csv) · [Original note](https://fangnster.pages.dev/notes/agent-rsi-transfer/)

## Experiments 284–285 · Does a better learner make a better teacher?

All nine adjusted intervals included zero in experiment 284. With feedback equalized at both stages in 285, teachers improved on their own tasks, yet none of 15 teaching comparisons passed every stability check.

[Experiments 284–285](experiments/284-285/README.md) · [CSV](experiments/284-285/teaching.csv) · [Original note](https://fangnster.pages.dev/notes/agent-rsi-teaching/)

## Experiment 296 · When better transfer comes at a cost at home

Replacing some examples improved transfer and reduced performance at home in both replay batches. Teachers using a fixed selection rule showed the same pattern.

[Experiment 296](experiments/296/README.md) · [CSV](experiments/296/tradeoff.csv) · [Original note](https://fangnster.pages.dev/notes/agent-rsi-tradeoff/)

## Data and citation

The [data guide](DATA.md) explains units, intervals, and how to check the published numbers. The files contain aggregate results. The implementation and individual simulation runs remain private.

For a specific result, cite the corresponding note and experiment number. For the collection, cite Ning Fang (2026), *AgentRSI — Evaluating recursive self-improvement in AI agents*, [research materials](https://github.com/fangnster/AgentRSI). See [CITATION.cff](CITATION.cff) and [BibTeX](references.bib).
