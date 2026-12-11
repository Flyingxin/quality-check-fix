# quality-check-fix

Cursor Agent Skill：在业务仓库上按 git 版本差分 **生成/更新测试用例 → 可自动化项自测自修 → 结果写回用例与禅道 → 推送修复分支**。

## 目录结构（Cursor 可识别）

本目录即标准 skill 包（与 `~/.cursor/skills/<name>/` 同构）：

```text
quality-check-fix/
├── SKILL.md                 # 入口（必有 YAML name/description）
├── README.md
├── 01-workflow.md
├── 02-case-generation.md
├── 03-zentao-fix.md
├── 04-zentao-mcp.md
└── templates/
    ├── test-case.md
    └── execution-record.md
```

| 安装位置 | 作用 |
| --- | --- |
| `~/.cursor/skills/quality-check-fix/` | 任意项目都能发现（推荐；本机已用目录联接指向本仓） |
| `<仓库>/.cursor/skills/quality-check-fix/` | 仅该仓库工作区发现（`auto-dev-process` 下已联接） |

不要再使用嵌套的 `skill项目/.cursor/skills/skill名/` 作为唯一布局——父仓打开时 Cursor 扫不到。

### 手动安装（换机器时）

```powershell
# 个人技能（全局）
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.cursor\skills" | Out-Null
cmd /c mklink /J "%USERPROFILE%\.cursor\skills\quality-check-fix" "C:\userData\me\auto-dev-process\quality-check-fix"

# 或直接复制
# Copy-Item -Recurse quality-check-fix "$env:USERPROFILE\.cursor\skills\quality-check-fix"
```

装好后新开 Agent 对话即可；触发词见下。

## 本地怎么用

1. 打开 **Agent** 对话（任意业务仓或本仓均可，需已安装到 `~/.cursor/skills` 或当前仓 `.cursor/skills`）。  
2. 尽量带上技能名，并给出前端（及需要时的后端）本地路径，例如：

```text
按 quality-check-fix：从测试分支切出自测，对订单模块生成/更新用例并自修
```

```text
quality-check-fix 同步禅道已解决单回测试用例，批量 id：123,456
```

常见触发词：`quality-check-fix`、`自测修复`、`生成更新用例并修复`、`同步禅道回用例`、`用例自修`。

## 规范优先级

1. **本技能新流程**（最高）  
2. 本技能内嵌的禅道定位 / 用例生成摘录  
3. 仓库内旧 quality-check / ZenTaoBugAssistant 文档  

与旧规范冲突时，**一律以本技能为准**。

## 依赖

- 业务前端（用例目录落在前端根下 `test-cases/`，可改名但需用户确认）  
- 可选后端路径（自修与契约对照）  
- **禅道 MCP**（建单 / 读状态 / 回写）；缺失时提示用户安装，并可协助配置（见 `04-zentao-mcp.md`）

## 产出约定（摘要）

| 路径 | 规则 |
| --- | --- |
| `test-cases/cases/*.md` | 用例设计稿；同模块只更新不新建 |
| `test-cases/results/*-执行记录.md` | 推进结果；通过绿 √ / 失败红 × / 待执行橙 · |
| `test-cases/results/*.json` 等 | **禁止**提交；跑测临时文件用完即删 |
