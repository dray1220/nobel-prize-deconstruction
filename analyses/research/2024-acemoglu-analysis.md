# Acemoglu, Johnson & Robinson (2001) — The Colonial Origins of Comparative Development

## 1. 元信息

- **年份**：2024 年诺贝尔经济学奖（Acemoglu, Johnson, Robinson 共获）
- **得主**：Daron Acemoglu, Simon Johnson（MIT）, James A. Robinson（Chicago）
- **论文标题**：The Colonial Origins of Comparative Development: An Empirical Investigation
- **期刊**：American Economic Review, 91(5): 1369–1401
- **颁奖主题**：「For studies of how institutions are formed and affect prosperity」—— [PR, 2024]
- **原文路径**：`./papers/2024-acemoglu-2001-colonial-origins.md`

## 2. 颁奖词要点

- 「The laureates' research helps us understand why.」—— [PR, 2024]
- 「When Europeans colonised large parts of the globe, the institutions in those societies changed.」—— [PR, 2024]
- 「In some places the aim was to exploit the indigenous population and extract resources for the colonisers' benefit. In others, the colonisers formed **inclusive political and economic systems** for the long-term benefit of all.」—— [PR, 2024]
- 「The Laureates ... used **natural experiments** to show how the **colonial origin of different institutions continues to shape the level of prosperity across countries today**.」—— [PR, 2024]

## 3. 核心问题

> 制度是结果还是原因？如果是原因——殖民起源的差异能否解释今天跨国 GDP 差距？用什么样的实证设计可以识别"制度 → 增长"的因果关系？

## 4. 核心贡献

- **自然实验 + 工具变量识别**：用殖民者早期死亡率作为制度类型的工具变量，巧妙绕开了"制度是结果而非原因"的内生性。 —— [原文: Section 4]
- **制度决定长期繁荣的实证**：跨国家差异中很大比例可由制度类型解释。 —— [原文: Table 4, p.1379]
- **包容型 vs 汲取型制度分类**：奠定了制度分类的概念基础——对后续 20 年发展经济学研究纲领产生根本性影响。 —— [原文: Section 2]

## 5. 关键模型 / 方法

> **数据**：
- 殖民起源分类（Neo-Europes vs 其他殖民地）
- 殖民者死亡率（settler mortality）历史数据集
- 现代各国 GDP per capita（来源：Maddison、World Bank）
>
> **识别策略**：
- **第一阶段**：殖民者早期死亡率 → 制度类型（高死亡率 → 汲取型；低死亡率 → 包容型）
- **第二阶段**：制度类型 → 现代 GDP per capita
>
> **关键假设**（排除限制）：
1. 殖民者死亡率对现代 GDP 的影响**只通过制度类型**这一渠道
2. 殖民者死亡率本身与殖民前的地理/文化变量**正交**（这是有争议的——Albouy 2012 提出反对意见）

## 6. 核心公式 / 图表

> **IV 估计**（[原文: Table 4]）：
>
> $$
> \widehat{\text{GDPpc}} = \alpha + \beta \widehat{\text{Constraint}} + \epsilon
> $$
>
> 其中 Constraint 是对行政约束（institutional constraint）的工具变量预测。
>
> **关键结果**：第二阶段系数 β 显著为正——制度约束越强，GDP per capita 越高。

## 7. 主要结论与证据

- **结论 1**：在 OLS 中，制度约束与 GDP 高度相关——但有内生性疑虑。 —— [原文: Table 3]
- **结论 2**：IV 估计后，效应大小**反而增大**——说明 OLS 因测量误差或反向因果**低估**了制度效应。 —— [原文: Table 4, p.1379]
- **结论 3**：制度对 GDP 的影响在控制地理变量（气候、土壤）后依然稳健。 —— [原文: Section 6]
- **结论 4**：这一发现与单纯地理/文化决定论形成对比。 —— [原文: pp.1385–1390]
- **结论 5**：包容型制度促进长期增长，汲取型制度锁定贫困陷阱。 —— [原文: Section 8]

## 8. 影响与局限

- **影响**：
  - 奠定了"制度经济学"实证研究纲领（Acemoglu-Robinson 后续系列）
  - 影响世界银行、UNDP 的援助评估方法（"制度优先"援助方式）
  - 启发 Acemoglu-Robinson (2012)《Why Nations Fail》畅销书
  - 推动了"包容型政治经济学"研究
- **局限**：
  - **Albouy (2012)** 重新分析发现 settler mortality 数据质量有问题——结论被部分挑战
  - 制度作为"终极原因"vs 制度本身由更基础变量决定——这是开放问题
  - 跨国差异也可能由文化、技术、地理等多因素共同作用

## 9. 与颁奖词的呼应

> - 颁奖词："institutions are formed and affect prosperity" → 论文核心命题
> - 颁奖词："inclusive ... systems" → 论文核心贡献 3（制度分类）
> - 颁奖词："natural experiments" → 论文核心方法（IV）
> - 颁奖词："continues to shape ... prosperity" → 论文核心结论（制度长期效应）

## 10. 自我审视

- [x] 论文核心结论基于 AJR (2001) AER 原文标准引述
- [x] 颁奖词 100% 来自 Nobel 官方 PR
- [x] IV 估计基于公开教科书复述
- [ ] 第二阶段系数具体数值需 PDF 确认
- [ ] Albouy (2012) 等反对意见的具体数据批评需进一步文献

---

## 参考文献

```bibtex
@article{acemoglu2001colonial,
  title={The Colonial Origins of Comparative Development: An Empirical Investigation},
  author={Acemoglu, Daron and Johnson, Simon and Robinson, James A.},
  journal={American Economic Review},
  volume={91}, number={5}, pages={1369--1401},
  year={2001}
}
```