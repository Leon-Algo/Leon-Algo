<div align="center">

# 李健 · Leon

### 把模型能力，做成企业自己的 AI 能力。

**大模型后训练 / 强化学习 / 企业 Agent**

中国电子（CEC）旗下 CET · 算法工程师 · 负责 AILab 核心强化学习方向

**[BranDeal](https://brandeal.ai/zh/docs)（原 CreaMate）联合创始人 · 技术核心负责人**

[技术文章](https://www.cnblogs.com/Leon-Algo) · [产品与作品](#创业产品与公开作品) · [专业背书](#专业背书)

</div>

---

企业采用 AI，最终要回答的是：**效果能否验证，部署能否自主掌握，成果能否进入日常工作。**

我的工作围绕这些问题展开。自 2024 年加入 CET，主导 **9 个 AI 项目从 0 到 1**，从模型训练推进到业务交付。

## 专业背书

| 研究与知识产权 | 创新实践与认证 |
| :--- | :--- |
| **SCI（JCR Q2）第一作者论文** · *Optical Fiber Technology*（2024） | **清北学子发起的 AttraX AI 黑客松 · 赛道一等奖**（团队，2026；我承担后端与算法开发） |
| **中国发明专利授权 2 项** · 网络路由规划方向（CN116827852A / CN117014364A） | **高级人工智能训练师**（2026） |
| [<img src="https://raw.githubusercontent.com/Leon-Algo/Leon-Algo/main/cert-minicpm-ambassador.png" width="120" alt="MiniCPM Ambassador 证书">](https://raw.githubusercontent.com/Leon-Algo/Leon-Algo/main/cert-minicpm-ambassador.png) **MiniCPM 全球大使 · 认证大使**（OpenBMB 面壁智能，S2 批次，2026；[证书大图](https://raw.githubusercontent.com/Leon-Algo/Leon-Algo/main/cert-minicpm-ambassador.png)） |

<details>
<summary>论文与专利信息</summary>

- 第一作者论文：*A Multi-Factor Intelligent Biologic Search Algorithm for Closed-Area Fiber Optic Network Planning*，*Optical Fiber Technology*，2024，82：103651。
- 发明专利授权：网络路由规划方法与系统（CN116827852A）；基于改进蚁群算法的网络路由规划方法与系统（CN117014364A）。

</details>

## 技术判断，要经得起业务检验

### 更小的模型，能否承担复杂业务？

在企业台账查询场景中，我主导私有化 Agent 的后训练体系，覆盖数据生产、监督微调、强化学习、奖励设计与评估。

**在同口径台账工具任务的模型裁判（Judge）评估中：**

| 模型 | 参数量 | 正确率 |
| :--- | ---: | ---: |
| 我主导训练的专用模型 | 20 亿（2B） | **86%** |
| 外部对照模型 A | 270 亿（27B） | 68% |
| 外部对照模型 B | 350 亿（35B） | 63% |

这一结果限定在该业务任务。它为企业私有化部署提供了一个经过任务评估的小模型方案；项目中的数据治理、训练与诊断方法，也成为后续 Agent 工作的基础。

### 端到端小模型，能否对齐线上大模型 Agent？

Text2MQL 端到端强化学习系统：建立「数据合成 → SFT 冷启动 → GRPO 强化 → 执行验证」闭环，基于 Qwen3-0.6B 把业务查询生成准确率从 **71% 提升到 83%**，达到线上 30B 级 Agent 相当水平；上下文压缩与 vLLM 部署使推理延迟降低 66%（60s → 19s）。

### 算法成果，如何走到使用者手里？

我主导 CADDrawer 智能绘图引擎，把结构化数据转成经过规则校验与空间布局的 DWG 图纸，通过钉钉工作台交付设计院使用。

**小时级手工绘图 → 分钟级生成，人力节省 80%+。**

从算法到文件格式、业务入口和用户交付，都是这项工作的组成部分。

<sub>以上为企业项目经历，指标来自项目内评估与交付记录；企业代码与业务数据未在此公开。</sub>

## 能为团队带来什么

**我的长项是把数据、训练、评估和业务交付串起来。** 从定位模型失效的原因，到把改进交到使用者手里，形成可持续迭代的工作链路。

如果你在寻找企业 Agent、模型后训练方向的工程伙伴，或正在判断一项 AI 能力如何落地，这些是我们可以深入讨论的工作。

## 创业产品与公开作品

### BranDeal · AI Creator Agent，让创作者的商单自动跑起来

我担任 **BranDeal（原 CreaMate）联合创始人、技术核心负责人**。产品是面向 TikTok、Instagram、YouTube 创作者的 AI Creator Agent：搭建创作者作品集（Portfolio）、发现与承接品牌商单（Brand Deals）、辅助内容规划，帮助创作者把内容生产与商业合作接成一条流水线。

[了解产品](https://brandeal.ai) · [产品文档](https://brandeal.ai/zh/docs)

企业工作之外，我也把研究与个人工程实践放在 GitHub，供你直接查看实现。

| 作品 | 可以了解的能力 | 入口 |
| :--- | :--- | :--- |
| **MIBSA 算法实验** | 路径规划算法与可视化，展示研究问题的代码实现。 | [代码与实验](https://github.com/Leon-Algo/MIBSAdemo_code) |
| **DesktopPets** | 同一 Swift 核心连接 macOS 与 Windows；从桌面交互到测试、双平台发布的工程实践。 | [源码](https://github.com/Leon-Algo/mac-desktop-pets) · [发布版本](https://github.com/Leon-Algo/mac-desktop-pets/releases) |

<details>
<summary>技术栈与工作范围</summary>

- **后训练**：PyTorch、SFT、GRPO / PPO、模型蒸馏、奖励设计。
- **数据与评估**：训练数据治理、LLM-as-Judge、工具调用评估、奖励投机诊断。
- **工程**：Python、FastAPI、MongoDB、vLLM、Linux 训练与部署。

</details>

---

### 代码之外，也把过程写下来。

在 [技术博客](https://www.cnblogs.com/Leon-Algo)（60+ 篇）和公众号 **拾光学迹**，我分享 AI 实践、技术方法与项目复盘；文章经自建流水线自动分发到博客园、掘金、知乎、B站、魔搭五个平台。欢迎从一个具体问题开始交流。

<sub>Leon · AI engineer working on LLM post-training, reinforcement learning and enterprise deployment.</sub>
