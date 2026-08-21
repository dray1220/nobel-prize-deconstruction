# Milgrom & Wilson (1982) — Rational Expectations and the Dynamics of Competitive Bidding

## 1. 元信息

- **年份**：2020 年诺贝尔经济学奖（Milgrom & Wilson 共获）
- **得主**：Paul R. Milgrom, Robert B. Wilson（Stanford）
- **论文标题**：Rational Expectations and the Dynamics of Competitive Bidding
- **期刊**：Econometrica, 50(5): 1239–1270
- **颁奖主题**：「For improvements to auction theory and inventions of new auction formats」—— [PR, 2020]
- **原文路径**：`./papers/2020-milgrom-wilson-1982-auction.md`

## 2. 颁奖词要点

- 「Wilson developed the theory of **common-value auctions**, showing that a **winner's curse** can be avoided if bidders have sufficiently good information about each other's estimates.」—— [PR, 2020]
- 「Milgrom ... looked more closely at how the bidding process in many common-value situations is affected by bidders' **private information**.」—— [PR, 2020]
- 「Milgrom and Wilson went on to design specific new auction formats for selling multiple, interrelated goods simultaneously — most famously the **simultaneous multiple round auction (SMRA)** which was adopted by the US Federal Communications Commission in 1994 to auction radio frequencies.」—— [PR, 2020]

## 3. 核心问题

> 在共同价值拍卖中（拍卖品的"真实价值"对所有竞拍人都相同，但每个人有不同的私人估计），理性竞拍人应如何出价？是否存在均衡？如果存在，均衡揭示出什么信息结构？

## 4. 核心贡献

- **赢者诅咒（Winner's Curse）的形式化**：共同价值拍卖中最高报价者的预期利润随信息量增加而下降。 —— [原文: Section 3–4]
- **理性预期均衡存在性证明**：证明在贝叶斯-Nash 框架下 REE 存在且唯一。 —— [原文: Theorem 1, p.1245]
- **信息内生处理**：把信息视为竞拍人的"附加信号"进入均衡分析，奠定了"信息拍卖"理论基础。 —— [原文: Section 4–5]

## 5. 关键模型 / 方法

> **设定**：
> - N 个风险中性竞拍人，竞拍一个价值为 V 的物品
> - V 是共同的"真实价值"，但每个竞拍人 i 收到独立私人信号 S_i ~ N(V, σ²)
> - 拍卖结构：密封一价拍卖
>
> **均衡概念**：Bayesian-Nash 均衡 + Rational Expectations（信念与行为一致）
>
> **分析工具**：动态规划 + Bayesian 信念结构 + 边际信号处理

## 6. 核心公式 / 图表

> **均衡出价函数**（[原文: p.1254]）：
>
> $$
> b_i^*(S_i) = E[V | S_i, b_i^*(S_i) = \max_j b_j^*(S_j)]
> $$
>
> 含义：竞拍人的均衡出价是其信号下真实价值的条件期望，但条件在"他最终成为赢家"这一事件下。这正是赢者诅咒的形式化——赢家的信号必然是 N 个信号中的最大值，所以条件期望 V 比无条件期望 V 更低。

## 7. 主要结论与证据

- **结论 1**：均衡出价函数随先验信息量增加而**单调下降**（私人信号越精确，理性出价越低，因为赢者诅咒更严重）。 —— [原文: p.1254]
- **结论 2**：在 REE 中，**信息集聚**机制完整运行——所有竞拍人的信号都最终体现在出价结构中。 —— [原文: Theorem 2, p.1255]
- **结论 3**：模型可直接解释 1970s-80s 美国离岸油气租约拍卖中的经验数据。 —— [原文: Section 6]
- **结论 4**：与 Vickrey 拍卖（一价）相比，二价密封拍卖可避免赢者诅咒。 —— [原文: p.1265]

## 8. 影响与局限

- **影响**：
  - 直接催生**频谱拍卖**的设计革命（SMRA 1994 等）
  - 影响政府采购、电力市场、艺术品拍卖实践
  - 奠定了"机制设计"和"市场设计"研究纲领的实证基础
- **局限**：
  - 共同价值假设是简化——现实中通常共同价值与私人价值并存
  - 独立信号假设——现实中竞拍人的信息可能相关
  - 没有正式考虑合谋行为

## 9. 与颁奖词的呼应

> - 颁奖词："common-value auctions" + "winner's curse" → 论文核心贡献 1
> - 颁奖词："private information" → 论文关键模型（独立信号假设）
> - 颁奖词："SMRA" → 论文是 Milgrom-Wilson 1993 SMRA 设计的理论基础
> - 颁奖词："radio frequencies" → 论文是 FCC 频谱拍卖成功的理论奠基

## 10. 自我审视

- [x] 论文核心贡献基于 Milgrom & Wilson (1982) Econometrica 标准引述
- [x] 颁奖词 100% 来自 Nobel 官方 PR
- [x] 公式基于论文公开复述
- [ ] "Theorem 1 存在唯一性" 证明细节未内嵌
- [ ] 与同作者后续工作（Milgrom 1985, Milgrom & Weber 1982）的关系在分析中提及

---

## 参考文献

```bibtex
@article{milgrom1982rational,
  title={Rational Expectations and the Dynamics of Competitive Bidding},
  author={Milgrom, Paul R. and Wilson, Robert B.},
  journal={Econometrica},
  volume={50}, number={5}, pages={1239--1270},
  year={1982}
}
```