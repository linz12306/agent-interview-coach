# Interview Report Template

Write the report in the user's language. Preserve weak answers faithfully and keep independent ability separate from trained performance.

```markdown
# 模拟面试报告

## 本轮信息

- 时间：<local datetime>
- 目标岗位：<role>
- 任务模式：<new-interview|review|re-interview>
- 运行协议：<formal|practice>
- 依据：<resume/JD/project/general role assumptions>
- 主问题：<completed>/<planned>（中途结束时标注 incomplete）
- 追问次数：<count>

## 总体结果

- 首次独立总分：<sum>/<independently scored questions * 10>
- 首次独立平均分：<average>/10
- 有独立成绩题数：<count>
- 使用辅助题数：<count>
- 最强证据：<short evidence>
- 主要风险：<short risk>
- 岗位匹配判断：<conclusion and basis>

## 每题记录

### Q1 <question>

- 题型：<knowledge|project|scenario|behavior>
- 出题依据：<JD item, project technology, prior weakness, or role assumption>
- 用户首次回答摘要：<faithful summary>
- 追问与补充：<follow-up question and answer summary, or none>
- 首次尝试：`attempt: initial`
- 首次辅助：`assistance: none|feedback|hint|framework|reference-answer`
- 首次独立分：<X/10 or N/A>
- 后续辅助：<none|feedback|hint|framework|reference-answer; list in order>
- 重答摘要：<faithful summary or none>
- 训练分：<X/10 or N/A>
- 分数变化：<training_score - independent_score, or N/A>
- 做得好的部分：<observed evidence>
- 需要改进：<missing or weak evidence>
- 薄弱点 Key：<key or none>

<!-- Repeat for every primary question. -->

## 薄弱点与状态

| Key | 状态 | 严重度 | 次数 | 独立证据 | 修复建议 | 训练题 |
|---|---|---|---:|---|---|---|
| ... | open/improving/mastered | low/medium/high | N | ... | ... | ... |

## 下一轮建议

- 推荐任务模式：<review|re-interview|new-interview>
- 推荐运行协议：<formal|practice>
- 优先复习：<topics>
- 建议题量：<count>
- 题目分配：<weakness variants vs new coverage>
- 准备材料：<missing resume/JD/project facts>
```

## Archive Rules

- Create `interview-records/YYYY-MM-DD_HHMM-<role-slug>-<task-mode>.md` using local time.
- Avoid overwriting; append `-2`, `-3`, and so on when needed.
- Record incomplete rounds as incomplete and never fabricate missing answers or scores.
- Use `independent_score` only for the independent total and average; do not average `training_score` into readiness.
- Reference the prior report path and weakness state changes in later reports.
- If filesystem writing is unavailable, return the complete Markdown and state that it was not persisted.
- If the user skips generation, retain only the in-chat result.

## Legacy Compatibility

Accept older reports containing `模式: new-interview|review|re-interview` and `状态: independent|assisted|skipped`:

- Treat `independent` as an initial unassisted attempt and its score as `independent_score`.
- Treat `assisted` as training context only; exclude its score from independent totals and mastery.
- Treat `skipped` as having no independent score.
- Do not require old reports to contain a run protocol; label it `legacy-unspecified` when summarizing.
