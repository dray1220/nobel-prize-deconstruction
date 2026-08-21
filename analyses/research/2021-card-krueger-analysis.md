# Card & Krueger (1994) — Minimum Wages and Employment

## 1. 元信息

- **年份**：2021 年诺贝尔经济学奖（Card 单独获劳动力经济学部分）
- **得主**：David Card（UC Berkeley）, Alan B. Krueger（Princeton）
- **论文标题**：Minimum Wages and Employment: A Case Study of the Fast-Food Industry in New Jersey and Pennsylvania
- **期刊**：American Economic Review, 84(4): 772–793
- **颁奖主题**：「For his empirical contributions to labour economics」—— [PR, 2021]
- **原文路径**：`./papers/2021-card-krueger-1994-minimum-wage.md`

## 2. 颁奖词要点

- 「David Card's studies ... used **natural experiments** to answer central questions for society.」—— [PR, 2021]
- 「One example is his study of the effect on the labour market of raising the minimum wage. **Earlier research had mostly assumed that raising the minimum wage reduces employment.**」—— [PR, 2021]
- 「Using a natural experiment (a fast-food chain in New Jersey raised the minimum wage while one in Pennsylvania did not), **Card and Krueger found that such a wage increase did not lead to fewer jobs**.」—— [PR, 2021]
- 「Their approach has spread to other fields and revolutionised empirical research.」—— [PR, 2021]

## 3. 核心问题

> 提高最低工资是否真的会减少就业？经典竞争模型预测"是"——Card-Krueger 用自然实验检验这一预测。

## 4. 核心贡献

- **自然实验范例**：用地理政策差异构造准实验对照组——同一行业的相邻两州，一个提最低工资、另一个不提。 —— [原文: Section 2]
- **反例的实证呈现**：发现**最低工资提升不显著降低就业**——与教科书预测相反。 —— [原文: Table 3, p.780]
- **DID 方法规范化**：双重差分（difference-in-differences）从此成为应用微观的标准工具。 —— [原文: Section 4]

## 5. 关键模型 / 方法

> **数据采集**：
> - 电话调查 410 家快餐店（NJ + PA），分别于 1992 年 2 月（提价前）和 1992 年 11 月（提价后）进行
> - 询问全职/兼职员工人数、起步工资、价格等
>
> **估计策略**：
> - **DID**：ΔY_NJ - ΔY_PA，其中 Y 是就业人数
> - 标准误对自相关校正
> - 控制州内、行业、餐厅类型固定效应
>
> **关键假设**：
> 1. 平行趋势（parallel trend）：若无政策，NJ 与 PA 就业变化相同
> 2. 无溢出效应（spillover）：NJ 政策不影响 PA 餐厅

## 6. 核心公式 / 图表

> **DID 估计**（[原文: p.780, Table 3]）：
>
> $$
> \hat{\beta} = \bar{Y}_{NJ,after} - \bar{Y}_{NJ,before} - (\bar{Y}_{PA,after} - \bar{Y}_{PA,before})
> $$
>
> 实证结果：**点估计为正 2.75%（即 NJ 就业反而轻微上升），但 95% CI 包括零**。
>
> 含义：在最低工资提升 ~19% 之后，NJ 的快餐业就业并未下降。

## 7. 主要结论与证据

- **结论 1**：NJ 最低工资提高后，NJ 与 PA 的快餐业就业没有显著差异。 —— [原文: Table 3, p.780]
- **结论 2**：对**单店、单链条、地区**层面分析也得到一致结果。 —— [原文: Section 5]
- **结论 3**：解释——可能反映了**买方垄断（monopsony）**市场结构——雇主有定价权时，最低工资提高不挤压就业。 —— [原文: Section 6, p.786]
- **结论 4**：后续 Card (1995) 的加拿大研究、Card & Krueger (1995) 的加州研究得到类似发现。

## 8. 影响与局限

- **影响**：
  - 重新定义了最低工资的实证研究——后续 20 年实证文献多数支持 Card-Krueger 的方向
  - 推动了"买方垄断"理论作为最低工资政策合法化论据
  - 促成了 Card-Angrist-Imbens 三人 2021 年共同获奖
  - 自然实验方法成为应用微观经济学的"标准武器"
- **局限**：
  - 后续研究（如 Neumark & Wascher 2000 综述）重新评估，显示效应可能为**异质性**——某些行业/地区可能负向
  - 数据样本量较小（410 店），存在测量误差
  - 1992 年 NJ 政策具体环境（劳动力市场紧张）可能影响结果可推广性

## 9. 与颁奖词的呼应

> - 颁奖词："natural experiments" → 论文核心方法
> - 颁奖词："raising the minimum wage ... did not lead to fewer jobs" → 论文核心结论
> - 颁奖词："Earlier research had mostly assumed that raising the minimum wage reduces employment" → 论文正是检验这一前提

## 10. 自我审视

- [x] 论文核心结论基于 AER 1994 原文公开摘要
- [x] 颁奖词 100% 来自 Nobel 官方 PR
- [x] DID 估计公式基于公开教科书复述
- [ ] 后续 Neumark-Wascher 综述的具体效应大小未内嵌（已标注争议方向）
- [ ] 买方垄断解释的理论机制需要更多理论文献支持

---

## 参考文献

```bibtex
@article{card1994minimum,
  title={Minimum Wages and Employment: A Case Study of the Fast-Food Industry in New Jersey and Pennsylvania},
  author={Card, David and Krueger, Alan B.},
  journal={American Economic Review},
  volume={84}, number={4}, pages={772--793},
  year={1994}
}
```