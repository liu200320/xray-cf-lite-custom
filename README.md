# xray-cf-lite

最小化 xray + Cloudflare 节点部署脚本。不需要面板，一个 Bash 脚本搞定。

## 适用场景

- NAT 小鸡（端口映射环境）
- Alpine / LXC 容器
- 低配机器（256MB 内存即可）
- 不想装 3x-ui 等面板

## 前置条件

### 服务器

- Linux（Debian/Ubuntu/Alpine/CentOS 均可）
- root 权限
- Bash 4+
  - Debian/Ubuntu 默认自带
  - Alpine 需要安装：`apk add bash`
  - CentOS 默认自带
- 脚本会自动安装 `curl`、`jq`、`unzip`（通过 apk/apt/yum）
- xray-core 由脚本自动下载安装（不依赖官方安装脚本，兼容非 systemd 环境）

### init 系统

- **systemd**（Debian/Ubuntu/CentOS 等）：自动使用 systemd 管理 xray 服务
- **OpenRC**（Alpine 等）：自动创建 `/etc/init.d/xray` 服务脚本

### Cloudflare

- 域名已托管在 Cloudflare
- 账号邮箱 + **Global API Key**（在 [Cloudflare Dashboard](https://dash.cloudflare.com/profile/api-tokens) -> API Keys -> Global API Key 查看）
- 脚本会自动处理 CF 安全规则（Bot Fight Mode、Security Level、Browser Check），无需手动操作
- 当前版本使用 Cloudflare Global API Key，建议仅在可信服务器使用，并避免将凭据或生成的订阅文件上传到公开仓库

### NAT 环境

如果服务器是 NAT（内网 IP，通过端口映射暴露服务），需要提前知道：

- SSH 端口映射（用于登录）
- 可用的端口映射（用于节点，至少 1 组，每个协议需要 1 组）
- 安装时按提示逐个输入每个协议的内部端口和外部端口

## 安装

### GitHub 一键运行

将以下文件上传到仓库的 `main` 分支根目录：

```text
xray_cf_lite.sh
cf_preferred_endpoints.txt
README.md
```

然后在 Linux 服务器上执行：

```bash
apk add bash curl jq
bash <(curl -fsSL https://raw.githubusercontent.com/liu200320/xray-cf-lite-custom/main/xray_cf_lite.sh)
```

脚本启动时会优先读取脚本同目录的 `cf_preferred_endpoints.txt`；通过上面的 GitHub 一键命令运行时，如果本地找不到该文件，会自动从同一个 GitHub 仓库下载。

首次运行后会注册快捷命令 `x`：

```bash
x
```

`x` 会重新拉取 GitHub 上的最新脚本。修改优选地址文件后，重新运行 `x` 时会自动获取最新列表。

### 自定义仓库地址

如果你使用自己的 GitHub 用户名或仓库名，需要同时修改脚本中的：

```bash
GITHUB_RAW_BASE="https://raw.githubusercontent.com/liu200320/xray-cf-lite-custom/main"
```

也可以运行前通过环境变量覆盖：

```bash
GITHUB_RAW_BASE="https://raw.githubusercontent.com/liu200320/xray-cf-lite-custom/main" \\
  bash <(curl -fsSL https://raw.githubusercontent.com/liu200320/xray-cf-lite-custom/main/xray_cf_lite.sh)
```

## 本地 CF 优选地址模式

如果不想使用默认的 `yx-auto.pages.dev` 订阅转换服务，可以在 GitHub 仓库根目录维护 `cf_preferred_endpoints.txt`，每行填写一个 CF 优选 IP 或域名：

```text
104.16.0.1
104.17.0.1:443
优选域名.example.com
```

当该文件存在且包含有效地址时，脚本会直接生成节点链接，不再调用 `yx-auto.pages.dev`。空行和 `#` 注释会被忽略，重复地址会自动去重并保留第一次出现的顺序。优选地址会作为连接地址，Cloudflare 域名仍写入 TLS SNI 和 WebSocket Host，以保持域名校验和路由正常。

部署或修改配置后会在服务器上生成：

- `/etc/xray-cf-lite/cf_lite_local_sub.txt`：逐行 VLESS/Trojan/VMess 节点链接，可复制到客户端导入。
- `/etc/xray-cf-lite/cf_lite_local_sub.txt.b64`：Base64 订阅内容，可被支持远程订阅 URL 的客户端识别，但本地文件本身不是公网 URL。

如果希望客户端通过“订阅链接”自动更新，需要把 `/etc/xray-cf-lite/cf_lite_local_sub.txt.b64` 通过 Nginx、Caddy、Cloudflare Worker 或其他 HTTPS 静态服务暴露出来。每次更新 GitHub 优选地址后，运行 `x` 并执行“修改配置”或重新部署，随后重新提供该文件。

删除或重命名 GitHub 仓库中的 `cf_preferred_endpoints.txt`，并删除服务器上的 `/etc/xray-cf-lite/cf_preferred_endpoints.txt` 后，脚本会恢复使用默认订阅转换模式。优选地址文件包含大量节点时，建议定期更新并重新运行 `x`。

## 功能

```
1. 安装节点        部署 xray + 配置 CF（DNS/SSL/Origin Rules）+ 生成订阅链接
2. 卸载            停止 xray + 回滚 CF 配置(DNS/SSL/Origin Rules) + 清理本地状态/凭据/订阅快照
3. 查看订阅        显示上次生成的订阅链接
4. 修改配置        修改 UUID / 端口 / WS 路径（可单改或全改）
5. 查看当前配置    显示域名、UUID、端口映射、xray 服务状态、订阅链接
6. 更新外部端口    NAT 换端口专用：只更新 CF Origin Rules，不重启 xray
```

## 安装流程中的可选项

| 选项 | 说明 | 默认值 |
|------|------|--------|
| 域名 | 绑定到 CF 的子域名 | 必填 |
| CF 凭据 | 邮箱 + Global API Key | 首次必填，之后自动复用 |
| 协议 | vless / trojan / vmess | 全部 |
| UUID | 节点身份标识 | 自动生成 |
| 端口 | xray 监听端口 | 随机（直连）/ 手动输入映射（NAT） |
| WS 路径前缀 | WebSocket 路径 | `/{UUID前8位}` |

## NAT 端口映射

脚本自动检测 NAT 环境。安装时按提示输入端口映射：

```
vless 内部监听端口(xray监听): 80
vless 外部映射端口(对外暴露): 15331
trojan 内部监听端口(xray监听): 8080
trojan 外部映射端口(对外暴露): 15333
vmess 内部监听端口(xray监听): 8443
vmess 外部映射端口(对外暴露): 15334
```

- 内部端口 = xray 在容器内监听的端口
- 外部端口 = 宿主机暴露的映射端口，写入 CF Origin Rules

**外部端口变了怎么办？**

选菜单 6，输入新的外部端口即可。只更新 CF Origin Rules，不重启 xray，几秒完成。

## 崩溃自动重启

xray 进程崩溃后 1 秒自动拉起，无限重启：

- **systemd**：通过 drop-in 配置 `Restart=on-failure`、`RestartSec=1`
- **OpenRC**：通过 `supervise-daemon` 的 `respawn` 机制，`respawn_delay=1`、`respawn_max=0`（无限）

## 文件说明

| 文件 | 路径 | 说明 |
|------|------|------|
| xray 二进制 | `/usr/local/bin/xray` | 自动下载 |
| xray 配置 | `/usr/local/etc/xray/config.json` | 自动生成 |
| 状态记录 | `/etc/xray-cf-lite/state.json` | 卸载回滚依据 |
| CF 凭据 | `/etc/xray-cf-lite/cf_account.json` | 权限 600 |
| 订阅快照 | `./cf_lite_last_links.txt` | 执行脚本的当前目录 |
| 本地优选地址 | `/etc/xray-cf-lite/cf_preferred_endpoints.txt` | GitHub 下载或本地配置缓存 |
| 节点订阅 | `/etc/xray-cf-lite/cf_lite_local_sub.txt` | 逐行节点链接 |
| Base64 订阅 | `/etc/xray-cf-lite/cf_lite_local_sub.txt.b64` | Base64 订阅内容 |
| OpenRC 服务 | `/etc/init.d/xray` | 仅 OpenRC 环境 |

## 工作原理

```
客户端 -> Cloudflare CDN (443/TLS) -> Origin Rules (改端口) -> 服务器外部端口 -> NAT -> xray 内部端口
```

- Cloudflare 代理域名，客户端通过 CDN 连接
- Origin Rules 将不同路径的请求转发到不同端口
- SSL 模式设为 `flexible`（CF 到源站用 HTTP）
- xray 使用 WebSocket 传输，每个协议监听独立端口
- 默认订阅链接通过 `yx-auto.pages.dev` 生成；仓库存在 `cf_preferred_endpoints.txt` 时，改为本地生成优选 IP 节点

## GitHub 上传检查清单

上传前确认仓库根目录至少有：

```text
xray_cf_lite.sh
cf_preferred_endpoints.txt
README.md
```

不要把以下文件上传到 GitHub：

```text
cf_lite_last_links.txt
cf_lite_local_sub.txt
cf_lite_local_sub.txt.b64
cf_account.json
state.json
```

其中订阅文件可能包含 UUID 和节点信息，Cloudflare 凭据更不能公开。

## 注意事项

- 安装时自动关闭 Bot Fight Mode / Security Level / Browser Check，卸载时自动恢复原值
- 卸载会完整恢复 CF 配置（DNS 记录、SSL 模式、Origin Rules）到安装前状态，并清理本地 state.json / cf_account.json / 订阅快照
- CF 凭据保存在服务器本地，不会上传到任何地方；输入时会实时校验，错误可当场重输（不会直接退出）
- 一台服务器同时只支持一组部署（再次安装需先卸载）

## 致谢

订阅服务基于 [xui-cf-deployer](https://github.com/byJoey/xui-cf-deployer) 项目的 `yx-auto.pages.dev`。
