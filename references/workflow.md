# Workflow

This workflow controls the complete report-generation process.

## 1. 信息检查

Check whether the user has provided:

- 性别
- 出生日期
- 出生时间
- 出生地

Birth location is required because the main chart must use true solar time.

If missing, ask only for the missing required fields.

Do not ask for optional information unless it is necessary for the user's request.

## 2. 真太阳时校正

Most users provide Beijing time.

Always convert Beijing time into true solar time before deciding the hour pillar.

Required steps:

1. Record the original Beijing time.
2. Identify birth location.
3. Estimate or obtain local longitude.
4. Apply longitude correction relative to 120°E.
5. Apply equation of time correction when possible.
6. Determine true solar time.
7. Determine the hour pillar based on true solar time.
8. If the hour changes, compare both charts briefly but adopt true solar time as the main chart.

The report must explicitly state:

- 原始北京时间
- 出生地
- 真太阳时校正逻辑
- 最终采用的真太阳时
- 最终采用的时柱

## 3. 排盘计算

Calculate or verify:

- 年柱
- 月柱
- 日柱
- 时柱
- 日主
- 十神
- 地支藏干
- 大运顺逆
- 起运时间
- 大运列表

Use `references/dayun-rules.md` when available.

If uncertainty exists, state it clearly.

## 4. 经典材料调用

Before giving conclusions, consult the logic represented by:

- 《穷通宝典》：调候、寒暖燥湿、月令气候。
- 《子平真诠》：格局、月令提纲、用神与相神。
- 《渊海子平》：十神、六亲、基础象义。
- 《三命通会》：综合格局、神煞、岁运经验。
- 《滴天髓》：气势、清浊、流通、命局精神。
- 《千里命稿》：旺衰、格局和现代化断法框架。
- 《协纪辨方书》：历法、节气、择时相关背景。
- 《果老星宗》：作为传统命理旁参，不可喧宾夺主。
- 《神峰通考》：格局成败、病药、用神思路。

These are supporting materials. They do not replace the report structure.

## 5. 原局分析

Analyze in order:

1. 日主分析
2. 十神分析
3. 五行平衡
4. 格局判定

Each core judgment should include:

- 结论
- 命局依据
- 经典支持
- 推理过程
- 现实表现
- 建议

## 6. 大运分析

Analyze:

- 大运排列总表
- 当前大运
- 各步大运整体趋势
- 未来两步大运
- 当前大运对原局的影响

Do not simply classify luck cycles as good or bad.

Explain what each luck cycle activates in the original chart.

## 7. 流年分析

Analyze:

- Current year
- Next 1–3 years by default

Each year should include:

- 干支
- 与原局关系
- 与大运关系
- 事业
- 财运
- 感情
- 健康
- 建议

## 8. 历史事件校准

Do not stop the first report to wait for feedback.

At the end of the report, propose 3–5 already-happened calibration points.

Each point should include:

- 年龄 / 年份
- 大运流年组合
- 可能发生的事件性质
- 为什么这个点可用于校准

After the user replies with feedback, update the analysis model and revise:

- 时柱判断
- 格局理解
- 用神强弱
- 大运重点

## 9. 完整报告输出

Generate the full report according to `references/report-template.md`.

Unless the user explicitly asks for a short version, use full-report mode.
