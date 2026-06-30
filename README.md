# Feynman Industry Explorer

**English** | [中文](#中文说明)

A Codex skill for Feynman-style industry exploration. It helps users quickly understand an unfamiliar industry through a guided exploration roadmap, familiar examples, visual industry maps, role-based analysis, and structured deliverables.

费曼式行业研究 Codex 技能：通过探索路线图、熟悉案例、可视化行业地图、身份视角分析和结构化交付物，帮助用户快速理解一个陌生行业。

> Skill name: `$feynman-industry-explorer`

---

## What This Skill Does

This skill turns industry research into a guided exploration process.

Instead of starting with a dense report, it first helps the user build intuition from familiar products, companies, services, and daily scenarios. Then it gradually moves into industry roles, industry maps, value flow, control points, user-role-specific analysis, and final deliverables.

It is designed for users who want to quickly answer:

- What does this industry actually do?
- Where does it appear in daily life?
- Who are the key players?
- How does value move through the industry?
- Which parts of the industry matter most for my role?
- What are the major misunderstandings and risks?
- What should I verify next?

---

## Core Idea

This skill uses Feynman-style explanation principles:

- Start with plain language.
- Use familiar examples before abstract concepts.
- Explain through analogies, diagrams, and simple contrasts.
- Avoid unnecessary jargon.
- Convert vague claims into verification questions.
- Help the user build understanding before producing a formal deliverable.

It does **not** force the user to write long restatements or practice speeches by default. The Feynman method is used as an internal explanation style, not as extra homework for the user.

---

## Exploration Workflow

The skill begins with a lightweight text roadmap so the user knows how the conversation will proceed.

```mermaid
flowchart LR
    A["1. Familiar Entry<br/>Start from products, companies, and scenarios the user knows"]
    B["2. Industry Roles<br/>Identify the players behind familiar examples"]
    C["3. Industry Map<br/>Connect upstream, midstream, downstream, customers, and applications"]
    D["4. Value Flow<br/>Find where value is created, retained, and controlled"]
    E["5. Role Lens<br/>Adapt the analysis to the user's purpose"]
    F["6. Deliverable<br/>Generate a visual industry understanding card"]

    A --> B --> C --> D --> E --> F
```

The opening roadmap is intentionally lightweight. The full industry map is introduced only after the user has built intuition through familiar examples.

---

## User Role Lenses

The skill adapts its analysis based on the user's identity or purpose.

```mermaid
mindmap
  root((User Role))
    Investment Research
      Cycle position
      Product mix
      Supply discipline
      Valuation expectations
      Verification indicators
    Content Creator
      Anti-common-sense angles
      Audience emotion
      Story hooks
      Visual examples
    Job Seeker
      Company types
      Role families
      Required skills
      Entry paths
    Entrepreneur
      User pain
      Willingness to pay
      Acquisition path
      Delivery risks
    Product / Operations
      User scenarios
      Workflow bottlenecks
      Competitor products
      Adoption triggers
    Sales / BD
      Buyer types
      Budget source
      Procurement process
      Objections
```

---

## Final Deliverables

By default, the skill asks for confirmation before generating files.

Typical outputs include:

```text
【Industry】-【Role Deliverable】.md
【Industry】-【Role Deliverable】.docx
assets/【Industry】Industry Map.png
assets/【Industry】Value Flow And Control Points.png
```

Final documents usually include:

| Section | Purpose |
|---|---|
| Industry First Impression | Build intuition before analysis |
| Familiar Products and Scenarios | Connect the industry to real life |
| Industry Map | Show core roles and structure |
| Value Flow and Control Points | Explain where value is created and retained |
| Role-Based Analysis | Focus on what matters to the user's purpose |
| Key Contradictions | Identify tensions and risks |
| Counterintuitive Points | Reveal common misunderstandings |
| Verification Checklist | Turn claims into research questions |
| Fact / Inference / Opinion Labels | Avoid false certainty |
| Sources and Update Notes | Support claims that require current data |

---

## Example Prompts

```text
Use $industry-explorer-card to help me understand the storage chip industry from an investment research perspective.
```

```text
Use $industry-explorer-card to help me understand the pet funeral industry as a content creator.
```

```text
Use $industry-explorer-card to help me explore low-altitude economy opportunities for entrepreneurship.
```

```text
使用 $industry-explorer-card，帮我从投资研究视角理解存储芯片行业。
```

```text
使用 $industry-explorer-card，帮我从内容创作者视角理解宠物殡葬行业。
```

```text
使用 $industry-explorer-card，帮我快速搞懂低空经济，我想找创业机会。
```

---

## Repository Structure

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── output-template.md
│   └── role-lenses.md
└── LICENSE
```

### File Overview

| File | Description |
|---|---|
| `SKILL.md` | Main skill instructions, trigger description, workflow, and behavior rules |
| `agents/openai.yaml` | UI metadata such as display name, short description, and default prompt |
| `references/role-lenses.md` | Role-specific analysis lenses for investment research, content creation, job search, entrepreneurship, product, sales, and general learning |
| `references/output-template.md` | Final deliverable template and diagram guidance |
| `LICENSE` | MIT license |

---

## Installation

Clone or download this repository, then place the skill folder inside your Codex skills directory.

Example:

```text
~/.codex/skills/industry-explorer-card/
```

The folder should contain:

```text
SKILL.md
agents/openai.yaml
references/output-template.md
references/role-lenses.md
```

After installation, invoke it with:

```text
Use $industry-explorer-card to help me understand [industry] from a [role] perspective.
```

---

## Notes

This skill is intended for industry understanding, research framing, and first-pass analysis. It does not provide investment, legal, medical, financial, or professional advice.

For current market data, company results, prices, regulations, market share, financing, or latest industry trends, Codex should verify information with up-to-date sources and cite them.

---

## License

MIT License

---

# 中文说明

`Feynman Industry Explorer` 是一个用于 Codex 的费曼式行业探索技能。它帮助用户通过探索路线图、熟悉案例、可视化行业地图、身份视角分析和结构化交付物，快速理解一个陌生行业。

> Skill 名称：`$industry-explorer-card`

---

## 这个 Skill 能做什么

这个 skill 会把行业研究变成一个有引导感的探索过程。

它不会一开始就生成一份很重的行业报告，而是先从用户熟悉的产品、公司、服务和日常场景开始，帮助用户建立直觉。随后再逐步进入行业角色、行业地图、价值流向、关键控制点、身份视角分析和最终交付物。

它适合帮助用户快速回答：

- 这个行业到底是做什么的？
- 它出现在我日常生活的哪里？
- 行业里有哪些关键角色？
- 价值是如何在行业里流动的？
- 从我的身份出发，最应该关注什么？
- 这个行业有哪些常见误解和风险？
- 下一步应该验证哪些问题？

---

## 核心思路

这个 skill 使用费曼式解释原则：

- 先讲人话，再进入专业分析。
- 先用熟悉例子，再讲抽象概念。
- 多用类比、图解和对照。
- 尽量减少不必要的黑话。
- 把模糊结论转成待验证问题。
- 先帮助用户建立理解，再生成正式交付物。

默认情况下，它不会要求用户写长篇复述，也不会要求用户练习演讲。费曼学习法在这里主要作为内部解释风格，而不是给用户增加额外作业。

---

## 探索流程

skill 开始时会先给用户一张轻量文字路线图，让用户知道接下来会怎么走。

```mermaid
flowchart LR
    A["1. 熟悉入口<br/>从用户听过的产品、公司和场景开始"]
    B["2. 行业角色<br/>识别熟悉案例背后的参与者"]
    C["3. 行业地图<br/>连接上游、中游、下游、客户和应用"]
    D["4. 价值流向<br/>找到价值在哪里产生、沉淀和被控制"]
    E["5. 身份视角<br/>根据用户目的调整分析重点"]
    F["6. 交付物<br/>生成图文版行业理解卡"]

    A --> B --> C --> D --> E --> F
```

开场路线图会保持轻量，不会一开始就展示完整行业地图。正式行业地图会在用户已经通过熟悉案例建立直觉之后再出现。

---

## 身份视角

这个 skill 会根据用户身份自动调整分析重点。

```mermaid
mindmap
  root((用户身份))
    投资研究
      景气位置
      产品结构
      供给纪律
      估值预期
      验证指标
    内容创作者
      反常识角度
      用户情绪
      故事钩子
      可视化案例
    求职者
      公司类型
      岗位族群
      能力要求
      进入路径
    创业/副业
      用户痛点
      付费意愿
      获客路径
      交付风险
    产品/运营
      用户场景
      流程卡点
      竞品产品
      采用触发点
    销售/BD
      客户类型
      预算来源
      采购流程
      成交阻力
```

---

## 最终交付物

默认情况下，skill 会在生成文件前先让用户确认。

典型输出包括：

```text
【行业】-【身份交付物】.md
【行业】-【身份交付物】.docx
assets/【行业】行业地图.png
assets/【行业】价值流向与关键控制点.png
```

最终文档通常包含：

| 模块 | 作用 |
|---|---|
| 行业第一印象 | 先建立直觉 |
| 熟悉产品与场景图解 | 把行业和现实生活连接起来 |
| 行业地图 | 展示核心角色和结构 |
| 价值流向与关键控制点 | 解释价值在哪里产生、沉淀和被控制 |
| 身份视角专项分析 | 聚焦用户最关心的问题 |
| 关键矛盾 | 识别行业张力和风险 |
| 反常识点 | 揭示常见误解 |
| 待验证清单 | 把结论转成研究问题 |
| 事实 / 推测 / 观点标注 | 避免虚假确定性 |
| 参考来源与更新提醒 | 支持需要时效性的信息 |

---

## 示例 Prompt

```text
使用 $industry-explorer-card，帮我从投资研究视角理解存储芯片行业。
```

```text
使用 $industry-explorer-card，帮我从内容创作者视角理解宠物殡葬行业。
```

```text
使用 $industry-explorer-card，帮我快速搞懂低空经济，我想找创业机会。
```

```text
Use $industry-explorer-card to help me understand the storage chip industry from an investment research perspective.
```

```text
Use $industry-explorer-card to help me understand the pet funeral industry as a content creator.
```

```text
Use $industry-explorer-card to help me explore low-altitude economy opportunities for entrepreneurship.
```

---

## 仓库结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── output-template.md
│   └── role-lenses.md
└── LICENSE
```

### 文件说明

| 文件 | 说明 |
|---|---|
| `SKILL.md` | skill 主说明，包含触发描述、工作流和行为规则 |
| `agents/openai.yaml` | UI 元数据，包括展示名称、简短描述和默认提示词 |
| `references/role-lenses.md` | 不同身份的分析视角，包括投资研究、内容创作、求职、创业、产品、销售和通用理解 |
| `references/output-template.md` | 最终交付物模板和图表生成规范 |
| `LICENSE` | MIT License |

---

## 安装方式

下载或克隆这个仓库，然后把 skill 文件夹放入 Codex skills 目录。

示例：

```text
~/.codex/skills/industry-explorer-card/
```

文件夹中应包含：

```text
SKILL.md
agents/openai.yaml
references/output-template.md
references/role-lenses.md
```

安装后，可以这样调用：

```text
Use $industry-explorer-card to help me understand [industry] from a [role] perspective.
```

或者：

```text
使用 $industry-explorer-card，帮我从【身份】视角理解【行业】。
```

---

## 注意事项

这个 skill 用于行业理解、研究框架搭建和初步分析，不构成投资、法律、医疗、金融或其他专业建议。

涉及最新市场数据、公司业绩、价格、监管政策、市场份额、融资事件或行业趋势时，Codex 应使用最新来源进行核验并提供引用。

---

## License

MIT License

