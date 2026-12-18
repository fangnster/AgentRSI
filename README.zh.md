# AgentRSI

**智能体改了自己的学习规则，换个任务还有用吗？**

[方宁](https://fangnster.pages.dev/zh/about/) · [研究主页](https://fangnster.pages.dev/zh/research/agent-rsi/) · [English](README.md)

一个编程智能体可以修改修错的步骤，也可以修改自己筛选经验的规则。我做 AgentRSI，想知道在相同预算下，允许它改这条规则，究竟能多带来多少好处。

我先把问题缩小到一个选择。上一代留下两份经验，下一代应该继承哪一份？我先在模拟设施覆盖任务里比较了几种选择，接着看后代是否更会教，以及提升迁移能力要付出什么代价。[编程智能体的评测方案](protocol/README.zh.md)单独列出。在陌生代码库上能不能看到同样的效果，仍然要靠实验回答。

## 实验 282 · 先试一试，代价多大？

每组都有 46,080 次反馈机会。两份经验都先试学一遍，会用掉三分之一的预算。试学后按结果选择，平均得分为 **0.10634**。沿用上代胜者、把全部预算留给正式学习，平均得分为 **0.30516**。

![先试学的两组得分都在 0.105 左右，跳过试学的两组都在 0.305 左右。](experiments/282/feedback-budget.png)

这两组留给正式学习的预算不同。为了看清试学结果本身值多少，我让两组都用掉相同的试学预算，只有一组参考结果。参考结果带来的得分差为 **+0.00169**，95% 同时区间为 −0.00036 到 +0.00456，包含零。这次试学的临时权重和样本都没有保留。

[实验 282 全文](experiments/282/README.zh.md) · [四组得分](experiments/282/budget.csv) · [配对差值](experiments/282/contrasts.csv) · [网站原文](https://fangnster.pages.dev/zh/notes/agent-rsi-feedback-budget/)

## 实验 283 · 换一批教学样本，原来的优势还剩多少？

我先看两份经验分别带出的下一代表现如何，选出较好的一份，再固定这个选择。每次评测都用新样本。换掉教学样本和反馈扰动后，相对随机继承的优势估计还剩原来的 **8.5%**。

![原始优势记作 100%。只换反馈扰动后还剩 44.6%，再换教学样本后还剩 8.5%，区间从 −5.9% 到 23.0%。](experiments/283/transfer.png)

最后一组的区间包含零。另一种抽样方法也没能复现后两种条件之间的下降方向，因此不能把这次估计的降幅当成稳定规律。

[实验 283 全文](experiments/283/README.zh.md) · [教学条件](experiments/283/transfer.csv) · [更换环境](experiments/283/environments.csv) · [网站原文](https://fangnster.pages.dev/zh/notes/agent-rsi-transfer/)

## 实验 284–285 · 智能体自己学得更好，能教出更好的下一代吗？

第 284 轮九项代差的校正区间都包含零。第 285 轮把两段反馈都拉齐后，老师自己的成绩提高了，15 项教学比较没有一项通过全部稳定性条件。

[实验 284–285](experiments/284-285/README.zh.md) · [CSV](experiments/284-285/teaching.csv) · [网站原文](https://fangnster.pages.dev/zh/notes/agent-rsi-teaching/)

## 实验 296 · 换一批练习题，为什么换了环境得分更高，留在原地反而更低？

替换部分教学样本后，两批模拟中迁移表现都改善了，原环境表现却有所下降。固定选题的老师也有同样的变化。

[实验 296](experiments/296/README.zh.md) · [CSV](experiments/296/tradeoff.csv) · [网站原文](https://fangnster.pages.dev/zh/notes/agent-rsi-tradeoff/)

## 数据和引用

[数据说明](DATA.md)列出了单位、区间和计算方法。仓库只提供汇总数据，核心实现和逐次模拟记录未公开。引用具体实验时，请注明实验编号和原文链接。另有 [CITATION.cff](CITATION.cff) 与 [BibTeX](references.bib) 可用。
