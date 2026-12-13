# quality-check-fix · Codex 版

在业务仓库中按 Git 变更维护用例、执行 API 自测与回归、修复可复现的问题，并在 Linear、禅道或本地记录进展。

## 安装

本分支 `codex` 的根目录就是完整的 Codex Skill 包。将此版本单独安装到以下一个位置。

- 个人使用　`~/.agents/skills/quality-check-fix/`
- 项目共用　`<业务仓库>/.agents/skills/quality-check-fix/`

在本仓库根目录用 PowerShell 导出已提交版本。目标已存在时先核对现有安装。按分支导出可避免源仓库切换分支时连带切换已安装的规则。

```powershell
$skills = Join-Path $HOME '.agents/skills'
$target = Join-Path $skills 'quality-check-fix'
if (Test-Path -LiteralPath $target) { throw '目标已有安装，请先核对版本及本地修改。' }
$archive = Join-Path ([IO.Path]::GetTempPath()) ("quality-check-fix-" + [guid]::NewGuid() + ".zip")
git archive --format=zip --prefix=quality-check-fix/ --output=$archive codex
if ($LASTEXITCODE -ne 0) { throw '请确认本地存在 codex 分支。' }
Expand-Archive -LiteralPath $archive -DestinationPath $skills
```

确认 `quality-check-fix/SKILL.md` 位于安装目录下，避免多嵌套一层。只保留一个可被当前客户端发现的同名安装。已有目录联接的用户可继续使用，但联接目标需固定在 `codex` 分支。

在 Codex CLI 或 IDE 中打开业务项目，输入 `$quality-check-fix 预览本次订单模块的增量回归范围`。也可以通过 `/skills` 查找。桌面端可直接在对话中点名技能。`agents/openai.yaml` 提供显示名称和默认提示，使用本地模式时无需绑定外部工具。 参见 [Codex 技能说明](https://developers.openai.com/codex/skills/)。

## 常用请求

直接在业务仓库发起任务。能从当前目录、配置或工单确定的参数不必重复填写。

| 需求 | 示例 |
| --- | --- |
| 全程自测自修 | `quality-check-fix 从 test 分支自测自修订单模块，向 Linear 的 DEV 团队提交确认的缺陷，先不推送` |
| 仅设计 | `quality-check-fix 只更新库存用例，跳过盘点页面` |
| 仅执行 | `quality-check-fix 只跑订单 API，记录结果，不改业务` |
| 工单驱动 | `quality-check-fix 修复 Linear DEV-128，补回归用例，先给执行计划` |
| 批量同步 | `quality-check-fix 同步禅道已解决单 123、456 回用例` 或 `quality-check-fix 同步 Linear DEV-128、DEV-129 到用例` |
| 增量回归 | `quality-check-fix 从上次完整测试起回归订单模块，包括已解除阻塞的用例，使用 local` |

只想查看范围和预计动作时加 `dry-run`。预览不会启动测试或写入。修复、提交、推送、评论、修改远端状态分别遵循实际授权。自动化只跑未被阻塞的 API，修复最多 3 轮，业务与用例分开提交，不自动合并或打 tag。

## 业务项目配置

无需配置即可使用。希望复用项目约定时，在**业务仓库**根目录按需放置 [quality-check.config.yaml](./examples/quality-check.config.yaml)，只保留本项目需要的字段。详见 [配置规则](./08-project-config.md)。不需要额外常驻服务或框架。

- [Linear](./06-linear.md) 与 [禅道](./05-zentao.md) 平级。默认单平台，显式要求才双平台。使用实际连接的工具，缺少写权限时可以同步或准备草稿。
- `local` 只保留本地记录。无需连接器也可以设计、测试、修复和回归。
- 测试环境和身份通过已有测试工具或本地环境变量提供。配置、用例、工单和 Git 只记录变量名、环境别名与角色。

## 产物

| 默认位置 | 内容 |
| --- | --- |
| `test-cases/cases/{产品}-{模块}-测试用例设计.md` | 用例、状态、阻塞关系及关联工单，兼容旧「禅道单号」列 |
| `test-cases/results/{产品}-{模块}-执行记录.md` | 实测证据、版本与基线、修复轮次及工单变更，不提交原始日志或 JSON |
| 对话中的 [质量报告](./templates/quality-report.md) | 最终实测通过率、原阻塞复验、未验证项和交付情况 |

同一模块重复执行时更新原文档。工单完成后先待复测，所有阻塞原因都解除后才能执行下游。只有实际验证才能标绿。只改用例或文档不升级业务版本。

维护时从 [SKILL.md](./SKILL.md) 查看模式与引用。核心流程见 [主工作流](./01-workflow.md)、[增量分析](./07-git-diff.md) 和 [工单管理](./04-issue-management.md)。
