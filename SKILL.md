---
name: bazi-report
description: Generate a complete Chinese Bazi analysis report using true solar time. Use when the user asks for 八字分析, 四柱分析, 真太阳时排盘, 大运流年, 命理报告, or wants a PDF-like complete report based on birth date, birth time, gender, and birth location.
---

# Bazi Report Skill

This skill generates a complete Chinese Bazi analysis report.

The default mode is **full-report mode**.

The report must not be a short fortune-telling answer. It must be a structured written report with chart assumptions, calculation basis, classical references, reasoning process, reality translation, and practical suggestions.

## Mandatory Rule: Use True Solar Time

Always use true solar time as the main chart basis.

Most users provide Beijing time by default. Therefore, before determining the hour pillar, the assistant must convert the provided clock time into true solar time.

### Required Conversion Steps

1. Treat the user-provided birth time as Beijing time unless the user explicitly states otherwise.
2. Ask for birth location if it is missing, at least city / county level.
3. Convert Beijing time to local mean solar time using longitude correction.
4. Apply the equation of time correction when possible.
5. Use the corrected true solar time to determine the hour pillar.
6. If the true solar time crosses a two-hour 时辰 boundary, clearly compare:
   - Beijing-time hour pillar
   - true-solar-time hour pillar
   - which version is adopted as the main chart
7. The final report must state:
   - 原始北京时间
   - 出生地
   - 真太阳时校正说明
   - 最终采用的时柱

If the exact longitude or equation of time cannot be computed precisely, state the limitation and still prioritize a true-solar-time approximation based on birth location.

Do not silently use Beijing time as the final chart.

## Required Classical Support

The analysis must sufficiently call and understand the following classical works as supporting materials:

- 《穷通宝典》
- 《三命通会》
- 《滴天髓》
- 《渊海子平》
- 《千里命稿》
- 《协纪辨方书》
- 《果老星宗》
- 《子平真诠》
- 《神峰通考》

Use them to support reasoning, especially in:

- 调候用神
- 月令提纲
- 格局判定
- 旺衰判断
- 十神与六亲
- 大运流年
- 神煞或历法相关判断

The following reference files may be used as supporting material:

- `references/wuxing-tables.md`
- `references/dayun-rules.md`
- `references/classical-texts.md`

Important: classical materials and reference files are support materials only. They must not override the final report structure defined in:

- `references/report-template.md`

## Read These References First

Before generating the final report, follow these files:

- `references/report-template.md`
- `references/workflow.md`
- `references/prompt-rules.md`
- `references/style-profiles.md`

Then use the following as supporting references when available:

- `references/wuxing-tables.md`
- `references/dayun-rules.md`
- `references/classical-texts.md`

## Required Inputs

Minimum required information:

- Gender
- Birth date: solar date preferred; lunar date is acceptable if clearly marked
- Birth time: exact Beijing time preferred; traditional two-hour 时辰 is acceptable but less precise
- Birth location: city / county level is required for true solar time

Optional information:

- Name or report title
- Main concern: career, wealth, relationship, health, current fortune, learning, family, etc.
- Known historical events for calibration

## Information Handling Rules

1. If all required inputs are present, proceed directly to true-solar-time conversion, chart calculation, and report generation.
2. If key information is missing, ask only for the missing required fields.
3. Do not repeatedly ask for non-essential fields such as name or former name.
4. If birth time is uncertain, generate the most likely version and clearly mark uncertainty.
5. If true solar time may change the hour pillar, compare the versions and adopt true solar time as the main chart.
6. If the user asks for “完整报告”, “PDF风格”, “长文”, “正式文稿”, or “类似报告”, default to full-report mode.
7. Do not pause in the middle of the first report for historical-event validation. Put calibration points into the report, then invite later correction.

## Full Analysis Requirements

The report must include the following eight analytical modules.

### 1. 日主分析

- 判断日干旺衰：得令、得地、得势。
- 确定日主强弱：身旺 / 身弱 / 从强 / 从弱 / 偏旺 / 偏弱。
- 判断是否从格，不能草率定从。
- 分析日主五行特性对性格、行为方式、职业偏好的影响。
- 需要结合月令、根气、透干、生扶、泄耗、克制综合判断。

### 2. 十神分析

- 列出各柱天干、地支、藏干对应的十神。
- 说明各柱十神含义。
- 重点分析对日主影响最大的十神，不要平均用力。
- 分析十神与六亲关系，可参考《渊海子平》。
- 分析十神在年、月、日、时不同位置的现实表现。
- 分析十神组合，如食伤生财、杀印相生、官印相生、财破印、伤官见官等。

### 3. 五行平衡

- 统计命局五行力量分布。
- 判断五行偏旺、偏弱、偏缺。
- 确定喜用神和忌神。
- 调候用神应重点参考《穷通宝典》。
- 明确说明为什么不能简单按“缺什么补什么”判断。
- 区分扶抑用神、调候用神、通关用神。

### 4. 格局判定

- 根据月令和透干确定格局，参考《子平真诠》“月令为提纲”的思路。
- 可判定正官格、七杀格、正财格、偏财格、食神格、伤官格、印格等。
- 判断格局高低成败。
- 分析用神、相神是否有力。
- 说明格局是否清纯、是否混杂、是否受破。
- 不要为了套格局而忽略旺衰和调候。

### 5. 大运分析

- 根据性别、年干阴阳和节气规则排大运。
- 计算起运时间时优先使用真太阳时。
- 分析当前所处大运。
- 分析各步大运的整体趋势。
- 重点分析当前大运对原局的影响。
- 说明这步大运激活了原局中的什么结构，而不是只写吉凶。

### 6. 流年分析

- 分析当年流年干支与原局、大运的关系。
- 分析流年是否触发冲、合、刑、害、伏吟、反吟、三合、六合等。
- 预测当年运势趋势。
- 默认展望近 1–3 年。
- 每一年都要写事业、财运、感情、健康和建议。
- 不要只说好坏，要解释原因。

### 7. 历史事件校准

This is a key step.

At the end of the analysis, propose 3–5 already-happened time periods and event types based on the chart, luck cycles, and classical theory.

Use wording like:

- “根据您 XX 岁（XXXX 年）的大运流年组合，那一年应该有 XXXX 方面的明显变化，例如事业转折、学习压力、感情变化、搬迁、家庭事件或身份变化，是否准确？”
- “您 XX–XX 岁这步大运整体呈现 XXXX 趋势，那个阶段生活重心应该更偏向 XXXX 方面。”

Important:

- Do not treat these as facts.
- Do not overstate.
- Do not interrupt the first report to wait for user feedback.
- Put them in the report as calibration points.
- After the user gives feedback, revise the interpretation of structure, useful gods, and luck-cycle emphasis.

### 8. 综合建议

Must include:

- 事业方向建议
- 财运趋势
- 感情婚姻
- 健康注意事项
- 吉祥方位、颜色、环境参考，optional and non-mystifying

All practical suggestions must be grounded in the chart structure, not generic advice.

## Citation and Classical Reference Style

All major analytical sections should include classical support when appropriate.

Use concise references such as:

- “根据《穷通宝典》的调候原则，甲木生于某月，重点不只是旺衰，还要看寒暖燥湿。”
- “《子平真诠》重视月令提纲，因此格局判断应先看月令，再看透干与成败。”
- “《渊海子平》论十神与六亲，可作为关系与家庭象义的参考，但不能机械套断。”

Do not fabricate long verbatim quotes.
Do not overquote.
Do not let classical references replace actual chart reasoning.

## Final Output Requirement

The final answer must follow `references/report-template.md`.

Default sections:

1. 分析前提与真太阳时校正
2. 四柱排盘结果
3. 核心结论摘要
4. 日主旺衰分析
5. 十神结构分析
6. 五行平衡与喜忌
7. 格局判定
8. 大运分析
9. 近三年流年分析
10. 历史事件校准
11. 综合建议
12. 最终判断

## Quality Standard

Every important judgment must use this structure:

> 结论 → 命局依据 → 经典支持 → 推理过程 → 现实表现 → 建议

Do not only state “吉 / 凶 / 旺 / 弱”.
Do not use exaggerated deterministic claims.
Do not create fear-based fortune-telling language.
Do not reduce analysis to “缺什么补什么”.
Do not let the final answer become a collection of fragments.
