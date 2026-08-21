# Nobel Prize Deconstruction (诺贝尔奖拆解)

> 把"年度诺奖"当作**可结构化的研究对象**：每个奖项 = 一条颁奖词 + 一篇/本获奖作品 + 一组衍生研究。
> 系统拆解的核心是**双源交叉验证**（颁奖词 + 原文/原作）+ **统一模板** + **双模板产出**（研究版 + 普通人版）。

---

## 这个仓库是什么

一套**通用化、可复用**的诺奖拆解流程 + 一份真实案例（2016-2025 诺贝尔经济学奖）。

**通用方法论**：
- [`skill/SKILL.md`](skill/SKILL.md) — 完整工作流（8 步 + 双模板 + 6 字段模板 + 知乎经验提炼）
- [`skill/templates/public-analysis-template.md`](skill/templates/public-analysis-template.md) — 普通人版 6 字段模板 + 反例库

**真实案例（2016-2025 经济学奖）**：
- 22 位得主 / 10 篇获奖论文
- 10 篇研究版解析（10 字段模板）
- 10 篇普通人版分析（6 字段模板 + 知乎风格参考）
- 1 份跨年度总结（研究版）+ 1 份跨年度总结（普通人版）

---

## 目录结构

```
nobel-econ-2016-2025/
├── papers/                              # 10 篇原论文元数据 + 索引
│   ├── INDEX.md
│   └── YYYY-author-YYYY-keyword.md
├── analyses/
│   ├── research/                        # 研究版（10 字段模板）
│   │   └── YYYY-author-analysis.md
│   └── public/                          # 普通人版（6 字段模板）
│       └── YYYY-author-public.md
├── summary/
│   ├── press-releases-2017-2025.md     # 颁奖词交叉验证源
│   ├── 2016-2025-summary.md            # 研究版跨年度总结
│   └── 2016-2025-public-summary.md     # 普通人版跨年度总结
└── skill/
    ├── SKILL.md                         # 主流程文档
    └── templates/
        └── public-analysis-template.md  # 普通人版模板
```

---

## 核心方法论（5 句话）

1. **三步**：① 元信息收集 → ② 原文下载 → ③ 统一解析
2. **双源**：① 颁奖词（官方）② 原文/原著（第一手）—— 每个论断至少 2 个独立来源
3. **一模板**：10 字段（研究版）/ 6 字段（普通人版）
4. **双模板产出**：研究版给学者 + 普通人版给大众 —— 互为补充，不是替代
5. **6 条经验（从一篇高质量科普回答提炼）**：去仪式化、决策处方化、类比边界声明、元学习视角、引用可追溯、条件反射清单

完整方法论见 [`skill/SKILL.md`](skill/SKILL.md)。

---

## 真实案例：2016-2025 诺贝尔经济学奖

| 年份 | 得主 | 普通人版工具 | 研究版 |
|------|------|--------------|--------|
| 2016 | Hart, Holmström | [→](analyses/public/2016-holmstrom-public.md) | [→](analyses/research/2016-holmstrom-analysis.md) |
| 2017 | Thaler | [→](analyses/public/2017-thaler-public.md) | [→](analyses/research/2017-thaler-analysis.md) |
| 2018 | Romer, Nordhaus | [→](analyses/public/2018-romer-public.md) | [→](analyses/research/2018-romer-analysis.md) |
| 2019 | Banerjee, Duflo, Kremer | [→](analyses/public/2019-banerjee-duflo-public.md) | [→](analyses/research/2019-banerjee-duflo-analysis.md) |
| 2020 | Milgrom, Wilson | [→](analyses/public/2020-milgrom-wilson-public.md) | [→](analyses/research/2020-milgrom-wilson-analysis.md) |
| 2021 | Card, Angrist, Imbens | [→](analyses/public/2021-card-krueger-public.md) | [→](analyses/research/2021-card-krueger-analysis.md) |
| 2022 | Bernanke, Diamond, Dybvig | [→](analyses/public/2022-diamond-dybvig-public.md) | [→](analyses/research/2022-diamond-dybvig-analysis.md) |
| 2023 | Goldin | [→](analyses/public/2023-goldin-public.md) | [→](analyses/research/2023-goldin-analysis.md) |
| 2024 | Acemoglu, Johnson, Robinson | [→](analyses/public/2024-acemoglu-public.md) | [→](analyses/research/2024-acemoglu-analysis.md) |
| 2025 | Mokyr, Aghion, Howitt | [→](analyses/public/2025-aghion-howitt-public.md) | [→](analyses/research/2025-aghion-howitt-analysis.md) |

**跨年度总结**：
- 研究版：[2016-2025 经济学奖 10 大主题脉络](summary/2016-2025-summary.md)
- 普通人版：[10 把思维工具速查表](summary/2016-2025-public-summary.md)

---

## 如何复用

这套 skill 可推广到**任何诺贝尔奖领域**（文学、医学、物理、化学、和平）。

最小启动命令：

```bash
# 1. 克隆仓库
git clone https://github.com/dray1220/nobel-prize-deconstruction.git
cd nobel-prize-deconstruction

# 2. 阅读方法论
cat skill/SKILL.md

# 3. 套模板（参考真实案例）
ls analyses/research/2016-holmstrom-analysis.md  # 研究版样例
ls analyses/public/2016-holmstrom-public.md      # 普通人版样例
```

---

## 文档质量硬性要求

1. **解析必须引用原文**——每个核心论断标注 `[PR]` 或 `[原文: X]`
2. **交叉验证**——每篇解析至少引用 2 个独立来源
3. **未确认内容标"未披露/待核"**——禁止编造数据、年份、人名
4. **文末"自我审视"**——列出未找到的字段和单源未交叉验证的内容
5. **普通人版必须区分** `[直接结论]` vs `[类比延伸]`
6. **中文输出**——符合中文用户偏好

---

## 引用

如果你在文章/项目里用到了这套方法论，欢迎引用：

```bibtex
@misc{nobel-prize-deconstruction-2026,
  author = {Ray},
  title = {Nobel Prize Deconstruction: A Systematic Skill for Decomposing Nobel-Winning Research},
  year = {2026},
  publisher = {GitHub},
  url = {https://github.com/dray1220/nobel-prize-deconstruction}
}
```

---

## 许可

MIT License — 你可以自由使用、修改、分发，前提是保留版权声明。

## 贡献

欢迎 PR 补充其他诺奖领域（文学奖 / 医学奖 / 物理奖 / 化学奖 / 和平奖）的拆解案例。
提交前请确认：
- 关键事实点有 `[PR]` 引用
- 普通人版区分了 `[直接结论]` vs `[类比延伸]`
- 文末有"自我审视"节