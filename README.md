# MathModel-SkillBench V0.9

这项研究比较同一个 DeepSeek V4.1 Flash（API 模型 `deepseek-flash`，推理档 `max`）在裸测和加载完整建模 Skill 时的表现。十个 GitHub Skill、四个本机 Skill，加裸模型基线，共 15 组、90 个题位。math-modeling 的本机入口与 XiaoMaColtAI 仓库重复，实际使用完整仓库版本，归入 GitHub 组并只计一次。逐题记录沿用历史编号 `local/math-modeling`。包内角色和子 Skill 随包加载。评分只覆盖建模、求解及验证。

## 主要结论

- 正式截卷纳入 76 题位，14 个空缺不计入均分。裸模型有四题可对照。51 份 Skill 同题答卷在封顶前平均低 **4.48 分**，封顶后平均低 **7.45 分**，其中 33 低、13 平、5 高。每格单次正式计分。
- 裸模型平均领先最多的分项是 **F 代码与复现**（1.83 分）。**A 问题理解**、**B 假设与数据**是 Skill 平均略占优的两项。被动遮阳中，`math-modeling-design` 的 F 项为 10/10，同题裸模型为 3.25/10。微网调控中，`Lucasuiii` 五份题定表通过复跑，最终 91.40 对裸模型 87.79。
- 已完成样本中，电池题的 Skill 耗时中位数 22.8 分钟，裸模型 37.1 分钟。舞蹈投票分别为 57.7 和 33.3 分钟。Token 字段保留输入、缓存命中、输出及推理用量。

## 实验限制

完整重复 90 个题位会增加运行时间和 API 费用，因此本轮只评估一个模型，每个题位只纳入一次正式计分，未安排多轮独立重复或跨模型复测。现有结果无法估计同一题位在多次运行中的波动，结论能否推广到其他模型也有待验证。

## 费用截图

DeepSeek 开放平台截图显示 **12 月 3–4 日（GMT+9）**、全部 API Key 的账户汇总为 **¥176.95、16,544 次请求和 2,647,752,794 Tokens**。截图口径覆盖整个筛选窗口，无法据此将金额精确分配到正式计分题位。

![DeepSeek 账户期间用量](deepseek-usage.png)

## 浏览结果与重算

- [90 题位评分和用量](slots.csv) · [逐项评分证据](https://github.com/zhxangzhx/mathmodel-skillbench/releases/tag/v0.9-deepseek) · [跨批次评分记录](score-history.csv)
- [逐题答卷](https://github.com/zhxangzhx/mathmodel-skillbench/releases/tag/v0.9-deepseek) · [工件文件与校验值](artifact-manifest.csv) · [大文件发布包](https://github.com/zhxangzhx/mathmodel-skillbench/releases/tag/v0.9-deepseek)
- [评分标准](https://github.com/zhxangzhx/mathmodel-skillbench/releases/tag/v0.9-deepseek) · [冻结记录](https://github.com/zhxangzhx/mathmodel-skillbench/releases/tag/v0.9-deepseek) · [参评来源](https://github.com/zhxangzhx/mathmodel-skillbench/releases/tag/v0.9-deepseek) · [题包校验](https://github.com/zhxangzhx/mathmodel-skillbench/releases/tag/v0.9-deepseek)

下载 Release 的 `source-and-evidence.zip`，解包后使用 Python 3.11 或更新版本执行 `python summarize.py`，无需 API Key，即可校验原子评分与封顶并重建 15 组得分表。[复跑答卷和重开实验](https://github.com/zhxangzhx/mathmodel-skillbench/releases/tag/v0.9-deepseek)

[完整 15 组逐题得分表](matrix.md)
