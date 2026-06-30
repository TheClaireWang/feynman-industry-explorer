---
name: industry-explorer-card
description: Guided industry understanding workflow for quickly making sense of an industry, market, sector, or business domain from a user role such as investment research, content creation, job search, product, sales, entrepreneurship, or general learning. Use when the user asks to understand, research, map, explore, evaluate, or create a deliverable for an industry; when they mention industry research, sector research, market research, "搞懂一个行业", "摸清一个行业", "行业理解卡", or want a visual Word/Markdown industry brief. The skill starts with a lightweight exploration roadmap, uses familiar products/companies/scenarios to spark curiosity, builds a formal industry map, identifies value flow and control points, applies the user's role lens, and asks for confirmation before generating final files.
---

# Industry Explorer Card

## Overview

Use this skill to guide a user from "I have heard of this industry" to "I can see the industry structure and know what to verify next." Act as an industry guide, visual explainer, and curiosity trigger; do not act like a report generator that dumps a dense analysis.

Default final deliverable: a visual industry understanding card, usually Markdown plus a Word document with diagrams. Infer the deliverable from the industry and user role; do not ask the user to design the output unless the request is ambiguous.

## Core Rules

- Start with intuition, not analysis.
- Open every run with a lightweight text exploration roadmap using visual symbols.
- Use familiar products, companies, services, and daily scenarios before formal industry structure.
- Prefer simple diagrams, arrows, tables, and examples over long paragraphs.
- Use curiosity triggers: guess questions, "you may think / actually" contrasts, and brief next-step previews.
- Do not include a Feynman expression section by default. Do not output 30-second, 3-minute, or 10-minute explanation versions unless the user explicitly asks for scripts, speeches, or presentation practice.
- Do not require the user to write long restatements. If interaction is useful, use low-friction choices: A/B/C, true/false, "which direction do you want to explore", or "generate / modify".
- Ask for confirmation before generating final files.
- Separate facts, inferences, and opinions in the final deliverable.
- For current market data, prices, policies, regulations, company results, market share, financing, schedules, or "latest/current" claims, verify with web sources and cite them.

## Opening Roadmap

At the beginning of each run, show a short text exploration roadmap. Do not generate an image roadmap by default. Use 5-7 steps and make it feel like a guided route, not a table of contents.

Use this template:

```text
你给我的信息是：

行业：【行业名】
身份 / 目的：【用户身份或默认身份】

我会自动把最终交付物设定为：【根据身份判断的交付物名称】。

本次探索路线：

① 熟悉入口
   先用你听过的产品、公司、场景建立直觉

② 行业角色
   看这些熟悉东西背后有哪些玩家

③ 行业地图
   把上游、中游、下游串起来

④ 价值流向
   找到价值在哪里产生、在哪里沉淀

⑤ 身份视角
   按你的身份筛出最该关注的问题

⑥ 交付物
   生成图文版行业理解卡

你不需要提前懂这个行业。我们先从最熟悉的东西开始。
```

At stage transitions, show a compact progress cue:

```text
当前进度：
[1] 熟悉入口 ✅
[2] 行业角色 ← 当前
[3] 行业地图
[4] 价值流向
[5] 身份视角
[6] 交付物
```

Use a visual roadmap image only in the final document or when the user asks for one.

## Workflow

### 0. Identify Industry And Role

Extract:
- industry or domain
- user role or purpose
- urgency or desired depth, if stated

If the industry is missing, ask for it. If the role is missing, default to "通用理解" and proceed. Do not ask what final deliverable the user wants; infer it.

Role-to-deliverable defaults:
- Investment research: 投研初筛理解卡
- Content creator: 视频/内容选题行业理解卡
- Job seeker: 求职进入判断卡
- Entrepreneur or side project: 机会切入口判断卡
- Product or operations: 产品机会理解卡
- Sales or BD: 客户与成交路径理解卡
- General learner: 通用行业理解卡

For role-specific guidance, read `references/role-lenses.md` when the user's role is known and the task needs tailored analysis.

### 1. Familiar Entry

Goal: make the industry feel close and understandable. Keep this short.

Output:
- one plain-language sentence explaining the industry
- 3-5 familiar products, services, companies, or scenarios
- one simple analogy
- 1-2 "do not misunderstand this as..." notes

Avoid deep frameworks, market size, company financials, jargon-heavy product taxonomy, and long tables in this stage.

Example style for storage chips:

```text
存储芯片行业，简单说，就是给电子设备提供“记忆能力”的行业。

你买手机时看到的 16GB + 512GB，就是理解它的入口：
- 16GB 更像临时记忆，帮助 App 运行
- 512GB 更像长期记忆，用来保存照片、视频和文件

先记住一句话：存储芯片不是“硬盘”这么简单，它是所有计算设备的记忆系统。
```

End with a curiosity preview:

```text
下一步我们从你熟悉的产品倒推：这些东西背后到底有哪些行业角色。
```

### 2. Familiar Product And Scenario Walkthrough

Goal: turn abstract industry concepts into concrete examples.

Use at least three familiar examples before the formal industry map. Include companies only as "position examples", not investment recommendations or verified supplier relationships unless sourced.

Preferred formats:
- "你熟悉的东西 / 背后相关环节 / 帮你理解什么" table
- arrow diagrams from product to industry roles
- "你可能以为 / 实际上" contrasts
- one low-friction guess question when useful

Example patterns:

```text
你买一台手机
        ↓
它需要运行 App，所以需要临时记忆
        ↓
它需要保存照片和视频，所以需要长期存储
        ↓
手机厂商向供应链采购存储组件
```

```text
你可能以为：AI 火了，所有存储公司都会同等受益。
实际上：更直接受益的往往是 HBM、Server DRAM、企业级 SSD 等高价值产品相关环节。
```

Keep interaction optional:

```text
猜一下：行业热起来以后，所有环节都会同等受益吗？
A. 会
B. 不会
```

If the user does not answer or says they do not know, provide the answer and continue.

### 3. Formal Industry Map

Goal: formalize the structure after the user has familiar anchors.

Output:
- a simple arrow map
- a player-type table
- key external variables

Use text diagrams in chat. For final files, create diagram images when feasible.

Example:

```text
上游基础能力
设备 / 材料 / 数据 / 工具 / 关键资源
        ↓
核心供给方
产品 / 服务 / 解决方案
        ↓
渠道 / 集成 / 平台
        ↓
客户 / 购买方 / 使用方
        ↓
最终应用场景
```

For each player type, explain:
- what it does
- why it matters
- what the role-specific user should watch

### 4. Value Flow And Control Points

Goal: identify where value is created, where it is retained, and who has control.

Do not title this section "money flow". Use "价值流向与关键控制点".

Answer:
- value starts from which user need or budget
- who creates value
- who perceives value
- who decides purchase or adoption
- where value is retained
- which control points matter

Common control points:
- pricing power
- channel access
- customer relationship
- standard-setting power
- regulatory permission
- supply capacity
- data or technology moat
- certification
- switching cost
- brand trust
- inventory or fulfillment capability

Use diagrams and examples. Avoid dense theoretical paragraphs.

### 5. Role Lens

Switch to the user's role. Only include the 4-6 most relevant questions for that role. Do not write a universal report for every audience.

Read `references/role-lenses.md` for role-specific prompts and output emphasis when needed.

Examples:
- Investment research: cycle position, product mix, supply discipline, company differentiation, valuation expectations, verification indicators.
- Content creation: anti-common-sense angles, conflicts, emotional hooks, visual examples, story arcs, audience questions.
- Job search: company types, roles, required skills, entry paths, risks, interview questions.

### 6. Contradictions, Misconceptions, And Verification

Keep this focused. Default to:
- 3-5 key contradictions
- 3-5 counterintuitive points
- 8-10 verification questions

Each important claim should turn into a verification question when possible.

Use:

```text
你可能刚刚升级的 3 个认知：
1. ...
2. ...
3. ...
```

This creates a sense of progress and should be brief.

### 7. Confirm Final Deliverable

Do not proceed silently to file generation unless the user already explicitly requested files.

Ask:

```text
我已经完成行业拆解，准备生成最终交付物。

将包含：
1. 行业第一印象
2. 熟悉产品、企业与场景图解
3. 行业地图
4. 价值流向与关键控制点
5. 【身份】视角专项分析
6. 关键矛盾
7. 反常识点
8. 待验证清单
9. 事实 / 推测 / 观点标注
10. 参考来源与更新提醒

默认生成：
- Markdown 可编辑版
- Word 图文版
- 行业地图图片
- 价值流向图片

是否生成？
```

If the user says "生成", create the files. If they ask to modify, revise the analysis first.

## Final Deliverable Structure

Read `references/output-template.md` before generating a final Markdown or Word deliverable.

Default final files:
- `【行业名】-【身份交付物名称】.md`
- `【行业名】-【身份交付物名称】.docx`
- `assets/【行业名】行业地图.png`
- `assets/【行业名】价值流向与关键控制点.png`

Use Word when the user wants a `.docx`, professional document, report, shareable artifact, or the workflow reaches final deliverable generation. If creating `.docx`, use the docx skill if available.

Do not include a Feynman expression section unless explicitly requested.

## Evidence Hygiene

For stable structural concepts, no web verification is required. For unstable or current claims, browse and cite sources:
- latest market size or forecast
- current leaders or market share
- recent company results or guidance
- product prices, inventory, capex, policy, regulation
- financing, M&A, supply relationships, release dates

Mark content as:
- Fact: publicly verifiable or stable definition
- Inference: reasoned conclusion from structure or sources
- Opinion: user-role-specific interpretation or recommendation

Never present investment, medical, legal, or financial action as certain. For investment research, explicitly state that the deliverable is an industry understanding and screening artifact, not investment advice.

