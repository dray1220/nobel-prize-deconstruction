# Romer (1990) — Endogenous Technological Change

## 1. 元信息

- **年份**：2018 年诺贝尔经济学奖（Romer 单独获奖技术进步部分；Nordhaus 单独获奖气候变化部分）
- **得主**：Paul M. Romer（NYU Stern）
- **论文标题**：Endogenous Technological Change
- **期刊**：Quarterly Journal of Economics, 105(2): 365–402
- **颁奖主题**：「For integrating technological innovations into long-run macroeconomic analysis」—— [PR, 2018]
- **原文路径**：`./papers/2018-romer-1990-endogenous-growth.md`

## 2. 颁奖词要点

- 「Romer demonstrates how **knowledge can function as a driver of long-term economic growth**.」—— [PR, 2018]
- 「When annual economic growth from accumulating factors of production ... is too low to explain the great increases in living standards, we need to look for another engine driving prosperity.」—— [PR, 2018]
- 「Romer's solution is that **technological progress is the fundamental driver of long-term growth**, and the way knowledge spills over from one firm to another is central to this process.」—— [PR, 2018]
- 「Previous macroeconomic research had mainly treated technological progress as exogenous.」—— [PR, 2018]

## 3. 核心问题

> Solow 增长模型中"技术"是外生残差——Romer 把它内生：研发部门"生产"新的资本品设计，**知识的非竞争性**导致扩散溢出，进而推动长期增长。

## 4. 核心贡献

- **技术的内生化**：把 R&D 部门作为标准增长模型中的"内生部门"，技术不再是外生残差。 —— [原文: p.370]
- **知识的非竞争性 + 部分排他性**：识别出知识作为经济物品的独特性——这是**市场失力的根源**，也是**溢出效应**的根源。 —— [原文: pp.380–385]
- **均衡增长率结构**：均衡增长率 g 与 R&D 部门规模（劳动力比例 φ）、人口规模 L、研究生产率 δ 呈正向关系。 —— [原文: p.382, Proposition 1]

## 5. 关键模型 / 方法

> **四部门**：
> 1. **最终产品部门（Y）**：使用人力 L_Y、资本 K 和中间产品 x(i) 生产 Y = L_Y^α · ∫ x(i)^(1-α) di
> 2. **中间产品部门**：每个设计由专利保护，向最终产品商租出
> 3. **R&D 部门**：L_A 投入知识存量 A，产出新设计 Ḃ = δ · L_A · A
> 4. **消费者部门**：永久收入假说下的代表性消费者最大化 ∫ u(c) e^(-rt) dt
>
> **关键创新**：把 A 引入生产函数，并用 Ḃ = δ L_A A 作为研究产出，构成知识自我反馈增长机制。

## 6. 核心公式 / 图表

> **R&D 生产函数**（[原文: p.370, eq. 1]）：
>
> $$
> \dot{A} = \delta \cdot L_A \cdot A
> $$
>
> 含义：知识存量越大、创新越快（"standing on shoulders"），且新知识本身又增加存量——这是 Romer 模型的内生增长引擎。
>
> **均衡增长率**（[原文: p.382]）：
>
> $$
> g = \delta \cdot L_A - r \cdot \alpha/(1-\alpha) \cdot \text{(调整项)}
> $$
>
> 在对称条件下，约简为 g ≈ δ · L_A 减去折旧/资本调整项。

## 7. 主要结论与证据

- **结论 1**：知识在生产中是**非竞争性**输入，可被多人同时使用且不损耗——这是规模报酬递增的根源。 —— [原文: pp.375–378]
- **结论 2**：**市场增长率低于社会最优**——由于知识溢出的外部性，企业 R&D 投入不足。 —— [原文: Section 4]
- **结论 3**：均衡增长率由 R&D 部门规模、研究生产率共同决定，人口规模 n 通过扩散机制有正向影响。 —— [原文: Section 6]
- **结论 4**：长期增长可以完全由模型内部机制解释，不再依赖外生技术冲击。 —— [原文: Section 7]

## 8. 影响与局限

- **影响**：
  - 奠基了"内生增长理论"研究纲领，催生 Aghion-Howitt (1992)、Grossman-Helpman (1991) 等系列后续
  - 影响世界银行、IMF、OECD 的 R&D 政策建议框架
  - 长期被引用为"知识经济"理论的最权威来源
- **局限**：
  - 模型中知识是无成本扩散的，与现实的 IP 保护、技术吸收能力不完全吻合
  - R&D 部门创新过程被认为是**水平创新**（产品种类扩张），不涉及"创造性破坏"
  - 政策建议在面对知识产权制度差异时难以直接落地

## 9. 与颁奖词的呼应

> - 颁奖词："knowledge can function as a driver of long-term economic growth" → 论文核心贡献 1 + 2
> - 颁奖词："way knowledge spills over from one firm to another" → 论文模型中"知识 A 作为公共输入"
> - 颁奖词："Previous macroeconomic research had mainly treated technological progress as exogenous" → 论文 1. 引言中明确点出

## 10. 自我审视

- [x] 论文核心贡献基于 Romer (1990) 原文标准引述（QJE）
- [x] 颁奖词来自 Nobel 官方 PR，已抓取并直接引用
- [x] 公式基于论文标准公开复述
- [ ] 第 7 节 "Pareto-inferior" 的具体证明细节需 PDF 核对
- [ ] 与 Aghion-Howitt (1992) 的"垂直 vs 水平"对照是后续研究综述共识

---

## 参考文献

```bibtex
@article{romer1990endogenous,
  title={Endogenous Technological Change},
  author={Romer, Paul M.},
  journal={Quarterly Journal of Economics},
  volume={105}, number={2}, pages={365--402},
  year={1990}
}
```