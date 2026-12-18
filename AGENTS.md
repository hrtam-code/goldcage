# AGENTS.md — GoldCage 部署与运维手册（给自动化 Agent 读）

本文件写给在本机执行部署、排障的 AI Agent。按本文件直接执行即可；需要人拍板的地方已标 **[问用户]**。
仓库是 `jidouqie/goldcage` 的二次分发修改版（见文末「修改版特别约定」）。

---

## 1. 你要达成的结果

在一台 macOS 或 Windows 10/11 电脑上，用本仓库把 GoldCage 跑起来：

- Docker 里两套容器：`goldcage-net-1`（sing-box 透明代理网关）+ `goldcage-desktop-1`（Linux 桌面 + Claude Desktop / Claude Code / Chrome）
- 本机浏览器打开 `http://127.0.0.1:3000` 看到桌面，全部容器流量经宿主机代理出口
- 验收：`curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:3000` 返回 `200`，且 `docker compose exec -u root desktop box-check` 的容器内外出口一致

---

## 2. 前置条件（缺一项都不要往下做）

| 项 | 要求 | 检查命令 |
|---|---|---|
| Docker Desktop | 已安装并已启动，Linux 容器模式 | `docker info` 成功且含 `Server Version` |
| WSL2（仅 Windows） | `VirtualMachinePlatform`、`Microsoft-Windows-Subsystem-Linux` 已启用；`docker info` 的 OSType=linux | `wsl --status` |
| 本机代理 | 常驻运行，**一个混合端口同时支持 SOCKS5 和 HTTP**（Clash/Mihomo/v2rayN 默认就是），建议全局模式 | 见 §3.1 连通性测试 |
| 资源 | 内存 16 GB+、Docker 分 8 GB、磁盘余 15 GB+ | — |
| 浏览器 | Chrome 或 Edge（单窗口访问，不要开两个 GoldCage 标签页） | — |

**代理端口连通性测试**（把 `<PORT>` 换成实际端口）：

```bash
# macOS
curl -s -o /dev/null -m 8 -w '%{http_code}\n' --socks5-hostname 127.0.0.1:<PORT> https://www.gstatic.com/generate_204
curl -s -o /dev/null -m 8 -w '%{http_code}\n' -x http://127.0.0.1:<PORT> https://www.gstatic.com/generate_204
# Windows（PowerShell）
curl.exe -s -o NUL -m 8 -w "%{http_code}`n" -x http://127.0.0.1:<PORT> https://www.gstatic.com/generate_204
```

两条都应是 `204`（或 `200`）；不是就修代理，不要继续。

---

## 3. 两条部署路线（优先选 A）

- **A. 非交互手动部署** — Agent 执行，不需要人按键盘。**首选。**
- **B. 交互脚本** — 人坐在电脑前时用（双击），脚本会弹提问并自动写配置。

### 3.1 路线 A：手动部署（Agent 执行）

```bash
# 1) 克隆并进入仓库（仓库地址换成实际 GitHub 地址）
git clone <REPO_URL> goldcage && cd goldcage

# 2) 生成配置
cp .env.example .env
cp proxy/sing-box.json.example proxy/sing-box.json
```

编辑 `.env`（必须改的 2 项，其余用默认）：

```env
BOX_HOSTNAME=<一个像真实电脑的通用主机名，如 maya-desktop；不要留空，不要用 goldcage/ubuntu 这类显眼值>
PROXY_URL=http://host.docker.internal:<PORT>
```

编辑 `proxy/sing-box.json`，只改 `outbounds[0].server_port`（`dns` 段里也有 `server`，**别动**）：

```json
"server_port": <PORT>
```

Windows 另外两件事：

```powershell
# a) WSL/Docker 虚拟机有 DMI，需要启用硬件信息伪造覆盖层（macOS 不需要）
Copy-Item compose.dmi.yaml compose.override.yaml
# b) 放行 Docker 网段访问宿主机代理端口（否则 docker compose build 阶段 apt-get 会超时/被拒）
New-NetFirewallRule -DisplayName "GoldCage proxy <PORT> (Docker/WSL)" -Direction Inbound -Protocol TCP -LocalPort <PORT> -RemoteAddress 10.0.0.0/8,172.16.0.0/12,192.168.0.0/16 -Action Allow -Profile Any
```

如果使用 **v2rayN**，先确认它满足：核心基础设置里「允许来自局域网的连接」=开、「为局域网开启新的端口」=关、「开启第二个本地监听端口」=关，混合端口为 10808；改完点「确定」并重启 v2rayN，用 `netstat -ano | findstr 10808` 看到 `0.0.0.0:10808` 才生效。`v2rayN` **不会开机自启**，每次重启电脑后要人工先启动它。

然后构建启动（构建约 3–7 分钟，视网络）：

```bash
docker volume create desktop_config   # 名称需与 .env 的 DATA_VOLUME 一致；仅首次
docker compose build
docker compose up -d
```

注意：`compose.yaml` 固定了项目名 `goldcage`，同一台电脑不要在第二个目录再起一份，会顶掉正在跑的容器（多开用 `mac/new-instance.command` 或文档「一机多开」）。

### 3.2 路线 B：交互脚本（有人在场）

**macOS**（首次脚本会自动 `cp` 模板、问代理端口并测试连通、问共享目录、生成随机主机名；`mac/*.command` 已设 755）：

```bash
chmod +x mac/*.command   # 若从压缩包/Finder 丢失权限
./mac/start.command
# 若被 Gatekeeper 拦（从浏览器下载的 zip 才有），先执行：xattr -dr com.apple.quarantine .
```

**Windows**：双击 `windows\start.bat`（或 `powershell -NoProfile -ExecutionPolicy Bypass -File windows\goldcage.ps1 -Action start`）。脚本会问：代理端口（回车默认 7890）→ 数据目录（回车 = Docker 内部存储）→ 是否重启生效。首次还会按系统 DPI 自动写 `BOX_SCALE`（≥200% 用 2，其余用 1）。

**Agent 跑路线 B 时**：这些 `Read-Host`/`read -p` 提问会阻塞，只能用 stdin 喂答案或请人操作；不确定时退回路线 A。

---

## 4. 验收（部署后逐条核对，贴实际输出）

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"   # goldcage-net-1 Up、goldcage-desktop-1 Up、3000 映射
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3000   # 200
docker compose exec -u root desktop box-check                     # 容器出口 IP 与宿主机代理出口一致
docker exec goldcage-desktop-1 sh -c 'ps -o pid,etime,comm -C selkies,xfce4-session'  # 进程存在且 etime 在增长
```

浏览器验收由人完成：打开 `http://127.0.0.1:3000`，**只开一个窗口、保持前台 30 秒**，观察是否出现「Waiting for stream」或闪屏。**只用 `127.0.0.1` 或 `localhost`**，其他地址会因非安全上下文报 HTTPS 问题。

---

## 5. 已知故障与处置（均为实测踩过）

| 现象 | 原因 | 处置 |
|---|---|---|
| `docker compose build` 拉包超时/被拒 | 代理没开、监听 127.0.0.1 未开 AllowLAN，或 Windows 防火墙未放行 | 按 §2、§3.1 逐项查；容器内 `nc -vz host.docker.internal <PORT>` 返回 0 再构建 |
| 重启电脑后又构建失败 | v2rayN 没自启，10808 无人监听 | 手动开代理后重跑 |
| 桌面一直「Waiting for stream」/ 闪屏 | ① 开了两个 GoldCage 标签页互抢主画面流：只留一个；② 页面被切后台客户端会主动停推流：保持窗口前台；③ selkies 2.3.0 用默认 x264 软件编码推流数秒后进程无日志退出（无 core dump）：**本仓库 `compose.yaml` 已把默认编码器改为 JPEG（`SELKIES_ENCODER: ${SELKIES_ENCODER:-jpeg}`）**，刷新页面即可；别把默认值改回 `h264enc,jpeg` | 仍崩则临时 `docker exec goldcage-desktop-1 sh -c 'echo vpx > /run/s6/container_environment/SELKIES_ENCODER; s6-svc -r /run/service/svc-selkies'` 试 VP8/VP9（会随重建失效，属猜测未验证） |
| `goldcage.ps1` 在自动化会话里中途退出 | 脚本第 275 行 `Remove-Item compose.override.yaml -ErrorAction SilentlyContinue` 在带删除保护的环境报错 | 先 `touch compose.override.yaml` 占位再跑，或改走路线 A（正常双击不受影响） |
| 脚本说端口被占 / 两个容器抢 3000 | 另一个目录已起过默认实例 | 只保留一个；改 `.env` 的 `DESKTOP_PORT` 或多开 |
| 找不到 Docker 安装包 | 安装脚本（不在本仓库）需 `_installer\DockerDesktopInstaller.exe` | 用官方安装器或 `winget install -e --id Docker.DockerDesktop`，装完重启一次；`01-管理员运行-安装WSL2和Docker.bat` 方式仅当目标机根目录存在 `install-docker.ps1` 时可复用 |

---

## 6. 配置项速查（`.env`）

| 键 | 默认 | 说明 |
|---|---|---|
| `PROXY_URL` | `http://host.docker.internal:7890` | 构建期 HTTP 代理，端口与 `sing-box.json` 一致 |
| `BOX_HOSTNAME` | 空 | 首次启动随机生成；**手动部署须先填**；存在数据卷里之后不变 |
| `DESKTOP_PORT` | `3000` | 绑定 `127.0.0.1:${DESKTOP_PORT}`；Mac/Win 通用 |
| `BOX_SCALE` | `2` | Retina/4K 用 2，1080p 用 1 |
| `BOX_TZ` / `BOX_LANG` | `America/Los_Angeles` / `en_US.UTF-8` | 原项目固定洛杉矶；出口 IP 在美东想一致可自行考虑改不改 |
| `DATA_VOLUME` | `desktop_config` | `docker volume create` 同名 |
| `DATA_DIR` | 空 | 空=数据在 Docker 卷；也可指宿主机目录（有登录凭证，慎放） |
| `MEM_LIMIT` | `6g` | 建议 Docker 内存减 1.5–2 GB |
| `SELKIES_ENCODER` | `jpeg`（本仓库改动） | 不要改回 h264，会闪屏 |

---

## 7. 修改版特别约定（做任何提交/分发前必读）

- 代码许可：**PolyForm Noncommercial 1.0.0**，仅限非商业。必须保留 `LICENSE` 全文与其中 `Required Notice: Copyright 2026 jidouqie (https://github.com/jidouqie)`。
- 形象素材：壁纸与 `docs/assets/*`、Selkies 图标已替换为本修改版作者提供的图，沿用「Claude 大小姐 · 金丝笼」设定概念，基于 ZipZipPipe「Claude娘」二创，按 **CC BY-NC-SA 4.0** 使用；不包含在代码许可内。
- 署名保留位置：`LICENSE`、`README.md`、终端提示、网页客户端顶部条、应用菜单「关于」、`/etc/motd`。壁纸上的署名文字与桌面「关于本桌面·免费开源.txt」已移除，**不要加回去，也不要把其余署名位置删掉**。
- 不要提交：`.env`、`proxy/sing-box.json`（`.gitignore` 已排除）；不要提交 `compose.override.yaml`、`logs/`。
- 本仓库独有的默认值：编码器 `jpeg`、无字壁纸、无桌面说明文档。
- 敏感操作：容器里的 Claude 登录需本人在桌面终端跑 `claude` 完成，Agent 不要代填账号密码。

---

## 8. 常用运维命令

```bash
docker compose up -d                                   # 启动（已在运行就直接开 http://127.0.0.1:3000）
docker compose stop                                    # 停止
docker compose exec -u root desktop box-check          # 出口自检
docker compose exec -u root desktop box-update         # 一键升级 Claude 全家桶
docker compose build --pull && docker compose up -d    # 更新镜像（改了 desktop/ 或想换底座）
```
