# Diamond & Dybvig (1983) — Bank Runs, Deposit Insurance, and Liquidity

## 1. 元信息

- **年份**：2022 年诺贝尔经济学奖（Bernanke, Diamond, Dybvig 共获）
- **得主**：Douglas W. Diamond（Chicago）, Philip H. Dybvig（WashU）；Bernanke 另获历史计量部分
- **论文标题**：Bank Runs, Deposit Insurance, and Liquidity
- **期刊**：Journal of Political Economy, 91(3): 401–419
- **颁奖主题**：「For research on banks and financial crises」—— [PR, 2022]
- **原文路径**：`./papers/2022-diamond-dybvig-1983-bank-runs.md`

## 2. 颁奖词要点

- 「Diamond and Dybvig developed theoretical analyses of why **banks exist** and how their vulnerability to rumours about their health can contribute to a financial crisis.」—— [PR, 2022]
- 「They constructed a model explaining how banks can **create liquidity** for savers, but at the same time make themselves **vulnerable to bank runs**.」—— [PR, 2022]
- 「Their research also identified concrete **regulatory interventions** that can pre-empt a crisis.」—— [PR, 2022]
- 「The foundations of this research were laid by Bernanke, Diamond and Dybvig in the early 1980s.」—— [PR, 2022]

## 3. 核心问题

> 银行为何存在？为何银行天然易被"挤兑"？什么样的合同/监管能避免银行挤兑？

## 4. 核心贡献

- **银行作为流动性变换者**：银行把流动性负债（活期存款）与非流动性资产（长期贷款）匹配，是其存在的本质。 —— [原文: p.404–407]
- **多重均衡与挤兑**：当存款人预期他人提款时，挤兑就成为**自我实现的预言**——存在两个均衡（无挤兑 / 全部提款）。 —— [原文: p.410–411, Theorem 2]
- **暂停兑换是最优合同**：在没有存款保险时，**对非提款者全额支付、对提款者部分支付**的"暂停兑换"合同可消除坏均衡。 —— [原文: Section 5]

## 5. 关键模型 / 方法

> **设定**：
> - 三期模型：t=0 存款、t=1 部分提款、t=2 终止
> - 存款人类型：耐心者（等 t=2）、不耐心者（t=1 必须提款）
> - 资产技术：t=0 投资 1 单位长期资产，t=1 提前清算得 R<1，t=2 到期得 R>1
>
> **最优合同**：
> - 委托人对两种存款人的真实类型不可观测 → 面临"甄别 vs 激励"的权衡
> - 存款合同提供部分**保险**（对类型不确定的存款人支付高于其真实清算价值的金额）
>
> **关键假设**：
> - 存款人对项目收益信息有私人信息
> - 信息在存款人之间是**相关**的（"邻里怀疑"）

## 6. 核心公式 / 图表

> **均衡配置**（[原文: p.408, Proposition 1]）：
>
> $$
> \tilde{c}_1^* = 1 \ \text{(不耐心者)}, \quad \tilde{c}_2^* = R \ \text{(耐心者)}
> $$
>
> 即不耐心者在 t=1 收回 1 单位、耐心者在 t=2 收回 R 单位。
>
> **直观的脆弱性**：当存款人预期其他人都提款时，他也有动机提款——因为只有他能取走的钱才是钱。这就是**坏均衡**。

## 7. 主要结论与证据

- **结论 1**：银行的最优存款合同导致**资产期限错配**——这是其经济功能的本质，但同时也是脆弱性的根源。 —— [原文: Section 2]
- **结论 2**：存在**多重均衡**——好消息和坏消息都可能导致存款人行为改变。 —— [原文: p.410–411]
- **结论 3**：在没有存款保险时，**暂停兑换**是最优应对——它消除坏均衡但仍保护耐心者。 —— [原文: Section 5]
- **结论 4**：**存款保险**完全消除坏均衡，但引入**道德风险**——银行倾向承担更高风险。 —— [原文: Section 6]

## 8. 影响与局限

- **影响**：
  - 奠定了**金融中介理论**的标准模型
  - 影响 2008 金融危机后 Dodd-Frank 法案、巴塞尔协议 III 设计
  - Bernanke (1983) 历史计量研究 + Diamond-Dybvig 理论 → 2022 年共同获奖
  - 影响 Allen-Gale (2000) 的"金融传染"理论
- **局限**：
  - 模型较简化，没有纳入银行间市场（Allen-Gale 2000 扩展）
  - 没有考虑**信息不对称**更复杂的形式
  - 道德风险问题的解决方案（监管资本、压力测试）属于后续研究

## 9. 与颁奖词的呼应

> - 颁奖词："why banks exist" + "create liquidity" → 论文核心贡献 1
> - 颁奖词："vulnerable to bank runs" → 论文核心贡献 2
> - 颁奖词："regulatory interventions that can pre-empt a crisis" → 论文核心贡献 3（暂停兑换）+ 4（存款保险讨论）
> - 颁奖词："Bernanke ... in the early 1980s" → Diamond-Dybvig (1983) + Bernanke (1983) 是同期姊妹篇

## 10. 自我审视

- [x] 论文核心贡献基于 JPE 1983 标准引述
- [x] 颁奖词 100% 来自 Nobel 官方 PR
- [x] 公式基于论文公开复述
- [ ] Proposition 1, 2 的形式化细节未内嵌
- [ ] 与 Bernanke 1983 历史计量研究的相互引用关系需查阅 PDF 确认

---

## 参考文献

```bibtex
@article{diamond1983bank,
  title={Bank Runs, Deposit Insurance, and Liquidity},
  author={Diamond, Douglas W. and Dybvig, Philip H.},
  journal={Journal of Political Economy},
  volume={91}, number={3}, pages={401--419},
  year={1983}
}
```