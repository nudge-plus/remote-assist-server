# RustDesk Server Program

[![build](https://github.com/rustdesk/rustdesk-server/actions/workflows/build.yaml/badge.svg)](https://github.com/rustdesk/rustdesk-server/actions/workflows/build.yaml)

[**Download**](https://github.com/rustdesk/rustdesk-server/releases)

[**Manual**](https://rustdesk.com/docs/en/self-host/)

[**Configuration & environment variables**](docs/environment-variables.md)

[**FAQ**](https://github.com/rustdesk/rustdesk/wiki/FAQ)

[**How to migrate OSS to Pro**](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/installscript/#convert-from-open-source)

Self-host your own RustDesk server, it is free and open source.

> [!IMPORTANT]
> **Need more features?** [RustDesk Server Pro](https://rustdesk.com/pricing.html) might suit you better.
>
> **Want to develop your own server?** Start with [rustdesk-server-demo](https://github.com/rustdesk/rustdesk-server-demo), a simpler starting point than this repository.

## How to build manually

```bash
cargo build --release
```

Three executables will be generated in target/release.

- hbbs - RustDesk ID/Rendezvous server
- hbbr - RustDesk relay server
- rustdesk-utils - RustDesk CLI utilities

You can find updated binaries on the [Releases](https://github.com/rustdesk/rustdesk-server/releases) page.

## Configuration

`hbbs` and `hbbr` can be configured with command-line flags, environment
variables, or an `.env` / config file. Run `hbbs --help` or `hbbr --help` to see
the available flags.

The most common options:

| Option | Flag | Env var | Applies to | Purpose |
| --- | --- | --- | --- | --- |
| Key | `-k` | `KEY` | hbbs, hbbr | `hbbs` loads/generates one by default |
| Bind address | `-b` | `BIND` | hbbs, hbbr | Local IP address to listen on (default: all interfaces; requires 1.1.17+) |
| Port | `-p` | `PORT` | hbbs, hbbr | Listening port (hbbs `21116`, hbbr `21117`) |
| Relay servers | `-r` | `RELAY-SERVERS` | hbbs | Override when the relay uses a different address or a non-standard port |
| Force relay | — | `ALWAYS_USE_RELAY` | hbbs | `Y` disables direct connections |
| Log level | — | `RUST_LOG` | hbbs, hbbr | e.g. `debug` (default `info`) |

See **[docs/environment-variables.md](docs/environment-variables.md)** for the
full list of variables, the file/flag/env precedence rules, database and relay
bandwidth tuning, Docker image variables, and examples.

## Installation

Please follow this [doc](https://rustdesk.com/docs/en/self-host/rustdesk-server-oss/)

---

# 轻推定制修改说明（qingtui 分支）

本仓库 `qingtui` 分支在上游 `rustdesk/rustdesk-server` master（`691a45e`）基础上，增加了轻推 Token 认证与过期 Peer 清理。默认关闭开关（`QINGTUI_AUTH_ENABLED=N`），关闭时行为与上游完全一致。

## 1. 一致性核对结论

对照原开发副本 `/Users/chenyingyong/IdeaProjects/rustdesk-server`（分支 `qingtui @ 3f041fb`）：

| 项 | 结果 |
| --- | --- |
| 主仓库源码改动 | **一致**。`git diff 691a45e..3f041fb -- src` 与当前 `qingtui` 的 `git diff 691a45e..HEAD -- src` 完全相同；工作区对比仅多出 `.gitignore` 忽略的构建生成物 `src/version.rs`（不需要同步） |
| `.gitmodules` | **一致**。均为 `git@github.com:chenyingyong/hbb_common.git` |
| 子模块 `libs/hbb_common` 的 qingtui 改动 | **内容一致**（同样的 4 行 proto 新增），**唯一差异**：`PunchHoleRequest.qingtui_token` 字段号旧为 `12`，重建后改为 `13`（上游 `main` 已把字段 12 用作 `webrtc_sdp_offer`） |
| 子模块基线 | 旧：基于上游 `69cea8d`（浅克隆）`f185e3c`；新：基于上游最新 `main@4aa4ed2` 重建 `c534ee9`（多出 152 个上游提交） |

## 2. 分支与提交

- 主仓库：`nudge-plus/remote-assist-server` 分支 `qingtui`（本地 `qingtui` 分支跟踪它）；`origin` 指向上游 `rustdesk/rustdesk-server`，push 地址已设为 `no_push` 防误推
- 子模块 `libs/hbb_common`：`chenyingyong/hbb_common` 分支 `qingtui` @ `c534ee9`（另配置 `upstream` = `rustdesk/hbb_common` 用于同步上游）

| 提交 | 说明 |
| --- | --- |
| `465c9c8` | Add optional qingtui token verification on RegisterPk：新增 `qingtui_auth.rs`，RegisterPk 增加 token 校验闸门 |
| `f6eec0f` | Point hbb_common submodule to qingtui fork |
| `3c9fcf5` | Use SSH URL for hbb_common submodule |
| `c903295` | Remove expired peer records periodically：过期 Peer 定期清理 |
| `d470d23` | Verify qingtui token on PunchHoleRequest：PunchHoleRequest 增加 token 校验 |
| `3f041fb` | Log qingtui auth config at startup：启动时打印生效配置 |
| `12b30bd` | Rebase hbb_common qingtui onto upstream main：子模块指针改为重建后的 `c534ee9` |
| `6223653` / `d6e5cf9` | 子模块 URL 曾临时改为 nudge-plus，后改回 `chenyingyong/hbb_common.git` |

子模块 `qingtui` 分支提交（基于 `upstream/main@4aa4ed2`）：

| 提交 | 说明 |
| --- | --- |
| `cfe8d78` | Add qingtui_token to RegisterPk and QINGTUI_AUTH_FAILED result |
| `c534ee9` | Add qingtui_token to PunchHoleRequest and QINGTUI_AUTH_FAILED failure |

## 3. 主仓库改了什么

| 文件 | 改动 |
| --- | --- |
| `src/qingtui_auth.rs`（新增） | 开关读取 `enabled()`；`verify(token) -> Option<accountId>`：向 `QINGTUI_AUTH_URL` POST，请求头 `Authorization: Bearer <token>`，HTTP 2xx 且 JSON `code == 0` 才算通过，`accountId` 取自 `data.accountId`；token 不写日志 |
| `src/rendezvous_server.rs` | ① UDP RegisterPk 闸门：在 uuid/pk、id 长度、IP 限频之后校验 token，空 token 直接回 `QINGTUI_AUTH_FAILED`，非空则异步调 `verify` 并把结果经 `Data::RegisterPkAuth` 回投 io_loop，不阻塞；原注册逻辑原样抽成 `handle_register_pk`。② TCP 21116 / WS 21118 的 PunchHoleRequest 开头校验 token，失败回 `PunchHoleResponse.failure = QINGTUI_AUTH_FAILED`（新增 `send_punch_hole_auth_failed`）。③ io_loop 增加 5 分钟定时器（`PEER_CLEAN_INTERVAL = 300_000`）清理过期 peer。④ 启动日志打印 `qingtui auth enabled: url=..., peer_ttl=...s, clean_interval=300s` 或 `qingtui auth disabled`。⑤ `get_pk` 里 `IdPk` 路径跟随上游 hbb_common main（`e6fe9c3` 将 `IdPk` 从 `message.proto` 移到 `rendezvous.proto`）改为 `rendezvous_proto::IdPk` |
| `src/database.rs` | 新增 `delete_peers_before(ttl_secs)`：按 `created_at < datetime('now', '-<ttl> seconds')` 查询并删除 `peer` 表记录，返回被删 id 列表 |
| `src/peer.rs` | 新增 `PeerMap::clean_expired_peers(ttl_secs)`：调用数据库删除并同步清内存 map，日志 `qingtui: removed N expired peer(s), ttl=...s: [...]` |
| `src/lib.rs` | 增加 `mod qingtui_auth;` |
| `Cargo.lock` | 随 hbb_common 更新重算依赖，并固定 `ed25519 1.5.0` 使用 `signature 1.5.0`（否则会被解析到不兼容的 `signature 2.2.0` 导致编译失败） |
| `.gitmodules` | 子模块地址 `git@github.com:chenyingyong/hbb_common.git` |

## 4. 子模块 `libs/hbb_common` 改了什么

仅改动 `protos/rendezvous.proto`（4 行）：

| 位置 | 新增 | 字段号说明 |
| --- | --- | --- |
| `RegisterPk` | `string qingtui_token = 6;` | 新字段 |
| `RegisterPkResponse.Result` | `QINGTUI_AUTH_FAILED = 9;` | 新枚举值 |
| `PunchHoleRequest` | `string qingtui_token = 13;` | 新字段；原为 `12`，因上游 `main` 已用 12 作 `webrtc_sdp_offer` 故改为 `13` |
| `PunchHoleResponse.Failure` | `QINGTUI_AUTH_FAILED = 5;` | 新枚举值 |

> 客户端/探针联调必须使用同一份 proto：`RegisterPk.qingtui_token = 6`、`PunchHoleRequest.qingtui_token = 13`；token 值传轻推登录态 accessToken 原文（不带 `Bearer ` 前缀，服务端自己加）。

## 5. 配置项

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `QINGTUI_AUTH_ENABLED` | `N` | `Y` 开启 token 校验与过期清理；`N` 走上游原逻辑 |
| `QINGTUI_AUTH_URL` | 空 | 轻推 token 校验接口完整 URL（POST）；开启且为空时全部拒绝并打 error 日志 |
| `QINGTUI_AUTH_TIMEOUT_MS` | `3000` | 调用校验接口超时（毫秒） |
| `QINGTUI_PEER_TTL_SECS` | `7200` | peer 记录过期时间（秒），按 `created_at` 计算；`0` 关闭清理；仅在开关为 `Y` 时生效 |
| 清理周期 | 固定 5 分钟 | `PEER_CLEAN_INTERVAL = 300_000ms`，启动后立即执行一轮 |

## 6. 行为与错误码

- **注册（UDP 21116 `RegisterPk`）**：校验顺序 uuid/pk → id 长度 → IP 限频（`TOO_FREQUENT=4`）→ token 闸门；token 空或校验失败回 `RegisterPkResponse.result = 9`（`QINGTUI_AUTH_FAILED`）；成功走原注册流程回 `OK=0`
- **查询/打洞（TCP 21116 / WS 21118 `PunchHoleRequest`）**：token 空或校验失败回 `PunchHoleResponse.failure = 5`（`QINGTUI_AUTH_FAILED`）；成功走原逻辑（`ID_NOT_EXIST=0`、`OFFLINE=2`、`LICENSE_MISMATCH=3` 等不变）
- **失败响应只带错误枚举值**，不设 `other_failure`；空 token 与校验失败使用同一个错误码，服务端日志可区分
- **过期清理**：`QINGTUI_AUTH_ENABLED=Y` 且 TTL>0 时每 5 分钟删除超过 TTL 的 peer 记录（数据库 + 内存），在线设备下一次心跳会被要求重新注册（重新带 token 校验，`created_at` 重置）；已建立的远程会话不受影响
- 相关日志前缀：`qingtui auth:`（校验/开关）、`qingtui:`（清理）
