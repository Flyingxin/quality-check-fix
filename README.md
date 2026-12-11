# quality-check-fix

Cursor Agent Skill：在业务仓库上按 git 版本差分 **生成/更新测试用例 → 可自动化项自测自修 → 结果写回用例与禅道 → 推送修复分支**，供开发手工合入测试分支。

本仓是规范与编排，不是独立 IDE 插件。用 Cursor 打开本仓库（或把 skill 拷到目标项目 / `~/.cursor/skills/`）后，在 Agent 对话里触发。

## 本地怎么用

1. 打开 **Agent** 对话。  
2. 尽量带上技能名或触发词，并给出前端（及需要时的后端）本地路径，例如：

```text
按 quality-check-fix：从测试分支切出自测，对订单模块生成/更新用例并自修
```

```text
quality-check-fix 同步禅道已解决单回测试用例，批量 id：123,456
```

常见触发词：`quality-check-fix`、`自测修复`、`生成更新用例并修复`、`同步禅道回用例`、`用例自修`。

入口见 [`.cursor/AGENTS.md`](.cursor/AGENTS.md)；正文见 [`.cursor/skills/quality-check-fix/SKILL.md`](.cursor/skills/quality-check-fix/SKILL.md)。

## 规范优先级

1. **本技能新流程**（最高）  
2. 本技能内嵌的禅道定位 / 用例生成摘录  
3. 仓库内旧 quality-check / ZenTaoBugAssistant 文档  

与旧规范冲突时，**一律以本技能为准**。

## 依赖

- 业务前端（用例目录落在前端根下 `test-cases/`，可改名但需用户确认）  
- 可选后端路径（自修与契约对照）  
- **禅道 MCP**（建单 / 读状态 / 回写）；缺失时提示用户安装，并可协助配置（见技能内 `04-zentao-mcp.md`）
