# 为使用者在本机部署禅道开源版

只在 [禅道接入第 2 节](./05-zentao.md) 触发时执行。以下操作属于使用者运行 Skill 时的任务。安装、更新、审阅或测试 Skill 本身时不执行。选择 Linear、`local`、只读同步或 `dry-run` 时跳过本流程。

## 1. 确认安装位置与现状

1. 先说明将检查本机 Docker Desktop，缺失时安装、配置并启动，随后在本机部署禅道。确认终端对应使用者的桌面电脑。若在 SSH、远程开发机、容器、CI 或云端运行，不能把当前环境当作使用者电脑。WSL 中先核实对应的 Windows 宿主，Docker Desktop 装在 Windows 上。
2. 确认系统、架构和桌面支持情况，检查应用安装记录、应用路径与 `docker desktop status`（该命令可用时）。只有 Docker CLI 或独立 Docker Engine 不能证明已安装 Desktop。缺少 CLI、PATH 未刷新或服务未启动也不能作为重装依据。
3. 已安装则跳过下载安装，进入第 3 节。未安装则由 Agent 按第 2 节操作。涉及系统提权、组织审批、许可接受、重启或用户本人凭据时，说明具体动作，只把必须本人处理的步骤交给用户。不要代为接受协议、自动重启电脑或中断其他运行中的工作负载。

## 2. 缺少 Docker Desktop 时安装

按当前平台打开对应官方手册，核对受支持版本和硬件要求。从官方页面获取匹配架构的稳定版安装包，下载到系统临时目录，核对签名或官方校验值。使用实际下载路径执行安装，检查退出结果。若系统不支持或组织禁止安装，报告阻塞，不改用远程主机。

### Windows

- 按 [Windows 安装手册](https://docs.docker.com/desktop/setup/install/windows-install/) 检查系统支持、硬件虚拟化和 WSL 2 后端。运行 `wsl --status`、`wsl --version`，确认 WSL 至少为 2.1.5，并满足当前安装包要求。按 [WSL 命令说明](https://learn.microsoft.com/en-us/windows/wsl/basic-commands) 安装缺失组件（`wsl --install --no-distribution`）或更新旧版（`wsl --update`）。需要重启时先交接，恢复后复查。不改动已有 Linux 发行版。
- 新装优先使用当前用户模式和 WSL 2。在已核验的安装包所在目录执行以下 PowerShell 示例，安装器版本不支持相应参数时按官方手册调整。保留首次启动的许可确认。

```powershell
$installer = (Resolve-Path -LiteralPath '.\Docker Desktop Installer.exe').Path
$process = Start-Process -FilePath $installer -ArgumentList 'install','--user','--backend=wsl-2' -Wait -PassThru
$process.ExitCode
```

- 核对安装退出码，处理失败或待重启状态后再启动 Docker Desktop，确认使用 Linux 容器。仅在任务从 WSL 运行时用 `wsl -l -v` 核对目标发行版，按需启用 [WSL 集成](https://docs.docker.com/desktop/features/wsl/)。旧安装若已有可用的 Linux 后端，不强制切换。

### macOS

按 [macOS 安装手册](https://docs.docker.com/desktop/setup/install/mac-install/) 匹配 Apple 芯片或 Intel 安装包。在下载目录挂载 `Docker.dmg`，核实挂载点后运行包内安装器，完成后仅卸载本次挂载的镜像。示例假设挂载点是 `/Volumes/Docker`。

```sh
hdiutil attach Docker.dmg
sudo /Volumes/Docker/Docker.app/Contents/MacOS/install
hdiutil detach /Volumes/Docker
open -a Docker
```

### Linux 桌面

按 [Linux 安装手册](https://docs.docker.com/desktop/setup/install/linux/) 核对发行版、架构、KVM 及当前用户权限。按对应发行版配置官方软件源并安装 Docker Desktop 软件包。例如 [Ubuntu](https://docs.docker.com/desktop/setup/install/linux/ubuntu/) 在配置好官方源后运行 `sudo apt-get update`、`sudo apt install ./docker-desktop-amd64.deb`。使用 `systemctl --user start docker-desktop` 启动。注意 Desktop 与独立 Engine 的容器、镜像和卷彼此独立，不能因此判定原站点已消失。

## 3. 配置并验证 Desktop

1. 刷新当前会话的 CLI 路径。应用未启动时使用 `docker desktop start`（支持时）或系统应用启动方式。首次启动需要用户确认许可时等其操作。重复检查运行状态，最多等待 3 分钟，超时先诊断原因，不重复安装。
2. 用 `docker context ls`、`docker context inspect` 和环境覆盖项核对目标。只选本机 Docker Desktop 的 Linux 引擎，确认端点是本机管道或 Unix 套接字。禁止把安装指向远端引擎。不要修改全局默认上下文。**以下所有 Docker 引擎命令都要显式指定已核实的上下文**，示例中的 `desktop-linux` 按实际名称替换。
3. 执行 `docker --context desktop-linux version` 确认客户端和服务端均可用，再执行 `docker --context desktop-linux info --format '{{.OSType}}'` 确认返回 `linux`。若在 Windows 容器模式，先确认切换影响，再切回 Linux 容器并复验。只有完成这些检查才进入下一步。

## 4. 复用或创建单容器

按 [禅道官方镜像列表](https://www.zentao.net/downloads.html) 固定开源版 `22.7`，不使用 `latest`。按 [官方 Docker 部署手册](https://www.zentao.net/book/zentaopms/docker-1111.html?fullScreen=zentao&theme=default) 使用内置 MySQL 和 `/data` 持久卷，仅供本地测试。

- 先查 `docker --context desktop-linux ps -a` 和 `docker --context desktop-linux volume ls`。发现已有禅道时，按名称、标签、镜像、挂载和端口核实归属。已确认的合规站点运行中则复用，已停止则启动原容器并验证。不要为已存在的站点再执行 `run`。
- 同名异物、残留卷、来源不明或已有旧站时先核对。不得挂载未知旧卷、重建、删除或覆盖。明确要求并存时为新站另选独立的容器名、空卷和端口，记录实际值。
- 全新部署先确认宿主端口 `18080` 未占用，否则换空闲端口并同步修改访问地址。只发布到 `127.0.0.1`，不发布数据库端口。核实镜像架构适配后执行以下命令，拉取失败时先诊断，不降级到旧版。

```sh
docker --context desktop-linux pull hub.zentao.net/app/zentao:22.7
docker --context desktop-linux run -d --name quality-check-fix-zentao --label io.quality-check-fix.zentao=local --publish 127.0.0.1:18080:80 --env MYSQL_INTERNAL=true --mount type=volume,source=quality-check-fix-zentao-data,target=/data hub.zentao.net/app/zentao:22.7
```

## 5. 验收并继续工单任务

1. 核对容器处于运行状态。用 `docker --context desktop-linux port quality-check-fix-zentao 80/tcp` 读取实际映射。只有一条有效的本机回环映射时才继续，不猜端口。默认访问 `http://127.0.0.1:18080/`。
2. 最多等待 3 分钟，核对禅道页面内容。安装页或安装向导表示待初始化，协助完成可自动处理的配置，管理员凭据由使用者本人设置。数据库错误、异常页、跨站跳转和单独的 HTTP 200 都不能证明就绪。失败时检查原容器状态及必要的脱敏日志，保留数据卷。
3. 核实初始化后的登录页和实际版本 ≥ 22.5。向使用者报告 Desktop 状态、容器名、站点地址、版本、数据卷和剩余步骤。返回 [禅道接入第 3 节](./05-zentao.md) 配置并验证 MCP，再恢复原任务。不要将网站启动等同于已经能读写工单。
