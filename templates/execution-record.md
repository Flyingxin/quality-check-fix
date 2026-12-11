# 执行记录 · 输出模板

路径：`test-cases/results/{产品}-{模块}-执行记录.md`

## 落盘铁律

1. **只写本 Markdown**；禁止把跑测原始 `.json` / `.log` / 脚本 dump 提交进 `test-cases/`（本机临时文件用完即删，不进 git）。  
2. 同模块多次执行 → **就地更新**本文件，不平行新建。  
3. 流水「结果」列必须用下方色标符号（可用 HTML `span`，便于预览着色）。

## 结果色标（硬性）

| 含义 | 符号 | 推荐写法 |
| --- | --- | --- |
| 通过 | 绿色 √ | `<span style="color:#16a34a">√</span>` |
| 失败 | 红色 × | `<span style="color:#dc2626">×</span>` |
| 待执行 | 橙色 · | `<span style="color:#ea580c">·</span>` |

扩展（仍用文字备注，符号可叠加）：

| 含义 | 建议 |
| --- | --- |
| 阻塞 | `阻塞` + 橙色 · 或单独写「阻塞（源 UC-…）」 |
| 待复测 | `待复测` + 橙色 · |
| 跳过/手工未跑 | 橙色 · + 备注原因 |
| 规则校正后通过 | 绿色 √ + 备注「规则校正」 |

用例设计稿「状态」列、执行记录「结果」列 **同一套符号约定**。

---

## 文档骨架

```markdown
# {产品} · {模块} · 执行记录

| 项 | 内容 |
| --- | --- |
| 对应设计稿 | `test-cases/cases/{产品}-{模块}-测试用例设计.md` |
| 最近执行 | {YYYY-MM-DD} |
| 分支 / version | … |
| Base URL | … |
| 执行人 | Agent（quality-check-fix） / {姓名} |
| 鉴权 / 环境要点 | … |

## 摘要

| 指标 | 数量 |
| --- | ---: |
| 计划 | N |
| API 已执行 | n |
| <span style="color:#16a34a">√</span> 通过 | n |
| <span style="color:#dc2626">×</span> 失败 | n |
| <span style="color:#ea580c">·</span> 待执行 / 手工 / 阻塞 | n |

## 本轮修复

| 项 | 说明 |
| --- | --- |
| UC-… | … |

## 流水

| 时间 | 用例 | 结果 | 备注 |
| --- | --- | --- | --- |
| YYYY-MM-DD | UC-XXX-001 | <span style="color:#16a34a">√</span> | … |
| YYYY-MM-DD | UC-XXX-002 | <span style="color:#dc2626">×</span> | … |
| YYYY-MM-DD | UC-XXX-003 | <span style="color:#ea580c">·</span> | 待执行 / 手工 / 待复测 |

## 待确认 / 待部署

- [ ] …
```
