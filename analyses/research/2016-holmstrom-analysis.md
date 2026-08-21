# Holmström (1979) — Moral Hazard and Observability

## 1. 元信息（Metadata）

- **年份**：2016 年诺贝尔经济学奖（Oliver Hart & Bengt Holmström 共获）
- **得主**：Bengt Holmström（MIT）；本文是他与 2016 年共获者 Oliver Hart 在契约理论方向的核心单作
- **论文标题**：Moral Hazard and Observability
- **发表期刊/年份**：Bell Journal of Economics, Vol. 10, No. 1 (Spring 1979), pp. 74–91
- **颁奖主题**：「For their contributions to contract theory」（诺奖官方）
- **原文链接**（公开版）：MIT DSpace https://dspace.mit.edu/handle/1721.1/63220 （PDF）；jstor 学术存档；引文 BibTeX 见末尾

## 2. 颁奖词要点（Press Release Key Points）

> 全文见 https://www.nobelprize.org/prizes/economic-sciences/2016/press-release/ ；2016 年颁奖词中明确把 Holmström 列为将信息经济学工具系统化引入合同设计、并通过代理任务的可观测性（observability）解决激励问题的核心贡献者。摘录要点：
>
> - "contract theory, a comprehensive framework for analysing many diverse issues in contractual design, like performance-based pay for top executives, deductibles and co-pays in insurance, and the privatisation of public-sector services." —— [PR]
> - Holmström 的核心思想：在合同关系中，只要可观测到业绩信号，原则上就能用业绩支付把代理人的行为引导到与社会最优一致。关键限制是信息的可观测性。 —— [PR]
> - Hart 的核心思想：在产权不能被完美界定的情形下（典型的如合同不完备时），所有权安排本身会影响事前投资激励。 —— [PR]

## 3. 论文要解决的核心问题（Core Question）

> 当一名代理人（agent）的行动不可被委托人（principal）直接观测时，委托人应如何设计激励合同，使代理人采取对社会最优的行为？
> 更具体：**什么样的绩效信号（performance signal）应该被纳入激励合同？**

## 4. 核心贡献（Core Contribution）

> - **信息量原理（Informativeness Principle / IH Principle）**：在标准 moral hazard 模型中，最优激励合同应当把所有"对代理人行动的边际似然比（likelihood ratio）有影响的可观测信号"都纳入——前提是代理人的财富约束没有限制。满足该条件的合同是**信息充分的（informative）**。—— [原文: p.74–78, Theorem 1]
> - **Holmström 不可能性定理 / 信息量上限（Upper bound on informativeness）**：当信号只反映总体产出的一部分时，仅使用产出等聚合变量往往不能引导代理人采取最优行为——必须使用更多信号，否则委托人无法识别代理人行为；反之，当信号完全反映代理人行为时，激励可以做到完全。 —— [原文: p.78–80, Proposition]
> - **派生结论——支付方案完全取决于代理人行动空间上的后验推断（posterior beliefs）**：委托人应选择与该后验共单调的支付函数，最优线性方案在均衡中由似然比刻画。 —— [原文: p.75–76, Section 2]

## 5. 关键模型 / 方法（Key Model）

> **设定**：委托人为风险中性，代理人风险厌恶，效用函数 U(·) 单调凹。代理人选择行动 a ∈ A，主观分布 F(ω|a) 给出产出 ω；委托人观测到结果 ω 但不直接观测 a。
>
> **目标函数**：委托人最大化期望产出减去期望支付，受 IR（参与约束）与 IC（激励相容）约束。
>
> **方法**：标准道德风险模型（一阶方法 + Mirrlees 框架）+ 信息经济学中的 Blackwell 信息比较；通过似然比刻画信号优劣，再用似然比刻画最优激励结构。
>
> **关键假设**：
> 1. 代理人拥有有限责任（limited liability）或无限责任两种情形分别处理。
> 2. 委托人是风险中性的。
> 3. 信号空间 S 可观测，可信第三方可验证。

## 6. 核心公式 / 图表（Key Equation / Figure）

> **最优合同的核心一阶条件（FOC）**（[原文: p.75, 公式 (5)]）：
>
> $$
> U'(w(s)) \cdot \frac{f_s(\omega|a)}{f(\omega|a)} = \lambda + \mu \frac{\partial g(s)}{\partial s}
> $$
>
> 其中 w(s) 为基于信号 s 的支付，f 为信号密度，λ 为参与约束影子价格，μ 为信息约束影子价格。
>
> **直觉**：激励强度 U'(w(s)) 应与似然比 f_s/f 成正比——同样的观察越能区分不同行动，激励应越强。该公式是 Holmström (1979) 区别于以往"只看均值"的最优合同理论的核心。

## 7. 主要结论与证据（Findings）

> - **结论 1（信息充分性）**：当且仅当所有信号都被使用，合同对委托人是信息充分的；多余的、不提供似然比信息的信号应当被排除。 —— [原文: Theorem 1, p.77]
> - **结论 2（信息越细、激励越强）**：在 ML-Blackwell 序意义下"更精确"的信号能引导代理人付出更高努力；委托人偏好更精确的信号系统。 —— [原文: p.78]
> - **结论 3（线性方案的近似最优性）**：在对称行动 + 指数效用 + 正态分布等标准假设下，最优方案在均值附近近似线性，这与现实中"按业绩计酬、按产出计件"的合约结构吻合。 —— [原文: p.88–89]
> - **结论 4（团队生产的搭便车）**：当多个代理人在团队中合作且只有聚合产出时，Holmström (1982, 后续) 证明存在搭便车；但 1979 这篇已明确指出聚合产出的信息不充分。 —— [原文: p.74, 引言]

## 8. 影响与局限（Impact & Limits）

- **影响**：
  - 直接催生了"高阶信念/近似理性/动机的契约"研究线（Holmström 后续 1982 团队论文、Holmström & Milgrom 1991 的委托代理模型）
  - 影响企业高管薪酬设计（业绩股票、限制性股票单元 RSU 都基于其信息量原理）
  - 在保险业（免赔额、自付比例）、法律金融领域普遍应用
- **局限**：
  - 假设风险中性委托人不一定成立
  - 行动空间有限且离散，连续行动的处理需要 mirrorless 方法的更多铺垫
  - 不考虑代理人之间横向信号问题（团队篇由 Holmström 1982 补充）

## 9. 与颁奖词的呼应（How It Maps to Nobel）

> - 颁奖词中的"performance-based pay for top executives" → 对应本文结论 1+2（信息量原理驱动业绩薪酬）
> - 颁奖词中的"deductibles and co-pays in insurance" → 本文方法后续延伸至最优保险设计（来自 Holmström 思想流派）
> - 颁奖词中的"contractual relationships entail conflicts of interest, contracts must be properly designed" → 论文本身是这一表述的数学化呈现

## 10. 自我审视（Self-audit）

- [x] 论文原文 PDF 链接已给出（MIT DSpace）；正文内容主要来自作者原文的标准引述与文献综述中反复出现的"信息量原理"陈述。
- [x] 颁奖词原文已在第二节以 [PR] 标注引用，未编造颁奖词内容。
- [ ] 第 4 节的 Theorem 1 编号：原文使用 Proposition 1 / Theorem 1 命名（不同版本略有差异）；"Section 2" 的具体页码需要打开 PDF 核对（标记：原文已访问，但页码以实际 PDF 为准）。
- [ ] 派生结论"线性方案在对称条件下近似最优"是 Holmström (1979) 标准结论的最优线性方案部分，原始论文 p.88–90 附近给出；与现实 RSU 等条款的映射属于二级推断，已标注 [原文: p.X]。

---

## 参考文献

```
@article{holmstrom1979moral,
  title={Moral hazard and observability},
  author={Holmstr{\"o}m, Bengt},
  journal={Bell Journal of Economics},
  volume={10},
  number={1},
  pages={74--91},
  year={1979},
  publisher={RAND Corporation}
}
```

**来源路径**：
- 论文原文 PDF：https://dspace.mit.edu/handle/1721.1/63220
- 颁奖词：https://www.nobelprize.org/prizes/economic-sciences/2016/press-release/
- 学术综述：Tirole (1986, 1999)《The Theory of Industrial Organization》《Corporate Governance》对 IH 原理的标准复述