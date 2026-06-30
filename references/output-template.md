# Output Template

Use this template for final Markdown and Word deliverables. Adapt section titles to the user's role. Keep the document concise and visual.

Do not include:
- Feynman expression section
- 30-second / 3-minute / 10-minute explanations
- long transcript-style process notes
- every intermediate interaction

## Default Structure

````markdown
# 【行业名】-【交付物名称】

生成日期：【日期】
研究视角：【用户身份】
定位：用于行业理解和初筛，不构成投资、法律、医疗或其他专业建议。

## 1. 行业第一印象

- 一句话解释
- 它出现在日常生活哪里
- 一个生活类比
- 1-2 个不要误解的点

## 2. 熟悉产品、企业与场景图解

Use a table:

| 熟悉产品 / 企业 / 场景 | 背后相关行业环节 | 帮你理解什么 |
|---|---|---|

Use 1-2 arrow diagrams that start from familiar examples.

## 3. 行业地图

Insert `assets/【行业名】行业地图.png` when available.

Include a text fallback:

```text
上游基础能力
        ↓
核心供给方
        ↓
渠道 / 集成 / 平台
        ↓
客户 / 使用方
        ↓
最终应用场景
```

## 4. 价值流向与关键控制点

Insert `assets/【行业名】价值流向与关键控制点.png` when available.

Explain:
- value source
- value retention points
- key control points

## 5. 【身份】视角专项分析

Use the relevant role lens. Keep to the top 4-6 questions.

## 6. 关键矛盾

| 关键矛盾 | 为什么重要 | 需要验证什么 |
|---|---|---|

## 7. 反常识点

| 你可能以为 | 更准确的理解 |
|---|---|

## 8. 待验证清单

| 优先级 | 待验证问题 | 验证方式 |
|---|---|---|

## 9. 事实 / 推测 / 观点标注

| 内容 | 类型 | 说明 |
|---|---|---|

## 10. 参考来源与更新提醒

List only sources actually used. Add a reminder when information is unstable.
````

## Diagram Guidance

Create two default visuals when feasible:

1. Industry map:
   - top-level player types
   - arrows from upstream to downstream
   - familiar examples where helpful
   - avoid overcrowding

2. Value flow and control points:
   - start from user demand or budget
   - show value movement
   - mark control points
   - highlight why not all participants benefit equally

Use readable Chinese fonts and large labels. Avoid dense tiny text.

## File Naming

Use:

```text
【行业名】-【交付物名称】.md
【行业名】-【交付物名称】.docx
assets/【行业名】行业地图.png
assets/【行业名】价值流向与关键控制点.png
```

If a filename would be too long, shorten the deliverable name.
