[AgentRSI](../../README.md) · Experiments 284–285 · [Simplified Chinese](README.zh.md)

# Does a better learner make a better teacher?

[Ning Fang](https://fangnster.pages.dev/about/) · 2026-12-18 · [Original note](https://fangnster.pages.dev/notes/agent-rsi-teaching/)

I asked successive generations of agents to pick practice problems for the same learner. An agent could get better at solving the problems without getting reliably better at choosing them.

![All three adjusted intervals for generation three versus two include zero.](teaching.png)

[teaching.csv](teaching.csv) · [Data guide](../../DATA.md)

## Grade the teacher and the student separately

In [my earlier experiment](https://fangnster.pages.dev/notes/agent-rsi-transfer/), changing the practice set could change the result. Looking back, I had a simpler question. If one teacher gives a student more practice, how much credit should I give the teacher for a higher score?

In experiment 284, I gave each teacher the same teaching feedback budget across 1,536 simulated facility coverage environments. Learners started from matched starting points and took a fresh test. I compared each pair of three generations in three settings. The learner stayed home, moved to a new environment, or was replaced by a learner from that environment.

**All nine estimates favored the later generation. All nine adjusted intervals included zero.** The chart shows the three comparisons between generations three and two. Several comparisons shared teachers and inputs, so the nine positive signs do not count as nine independent replications.

## What if teachers get equal practice too?

In experiment 285 I reused the environments and equalized feedback at both stages, first as teachers learned and then as they taught. With practice, the teachers got better at solving the problems themselves. When they passed on their new way of choosing examples, **none of 15 primary teaching comparisons met all the prespecified criteria**.

One came close. With a local learner in a new environment, generation three beat generation two by 0.00958 on average. The adjusted 95% interval ran from 0.00063 to 0.01873. But the difference was negative in one of four blocks of environments. I also found no consistent advantage over a teacher with the same budget that kept its selection rule fixed.

The agents could change how they chose examples. The learning algorithm stayed fixed. Whether coding agents can improve on unfamiliar repositories remains open. I next looked at [what the learner gives up to improve transfer](https://fangnster.pages.dev/notes/agent-rsi-tradeoff/).
