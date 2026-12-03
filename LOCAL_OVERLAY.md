# Local Botmux development checkout

This checkout is a private development workspace. Preserve existing local commits
and in-progress changes. Source changes are delivered through public upstream PRs,
not deployed from this checkout.

- `master` is the working branch. It may diverge from `origin/master` and may
  carry uncommitted changes while work is in progress.
- Botmux plugins live in separate repositories and are used for supported
  extension points: skills, MCP servers, CLI commands, dashboard pages, host
  services, and plugin-owned card actions.

## Remotes

- `origin` — private repository (`code.byted.org:wangchao.2048/botmux`),
  preferred source for this workspace.
- `upstream` — GitHub fork reference, useful for comparison.
- `botmux-public` — public Botmux upstream (`deepcoldy/botmux`).

Fetching or merging is an explicit action. Use a separate worktree for a clean
comparison when needed; preserve in-progress changes in this checkout.

## Version source

本仓库版本号以实际从 `botmux-public`（`deepcoldy/botmux`）拉取的公共上游版本为基础。
同步或部署时，核对本轮 public 提交和对应的版本信息，并记录来源提交及 tag。
如果 public 源码中的 `package.json.version` 为 `0.0.0` 占位值，核对对应的公共上游
tag / Release；无法确认时明确标记版本基准待确认，保留 public 提交标识。
不要直接沿用历史本地版本或 `upstream` fork 的版本作为基准。

## Plugins first

The S1 Ask receipt/authority path and the built-in Ask card renderer cannot be
plugins in Botmux 3.18.13. Botmux reserves the `ask_` callback namespace and has
no general daemon/worker hook. Those changes therefore remain in this checkout.

## Legacy overlay update script

`scripts/update-local-overlay.sh` encodes an older workflow that required a
clean worktree and an overlay integration branch rebased on `origin/master`.
It is optional and is not required for ordinary development.

## Build and deployment

本机生产仅使用已正式发布的官方版本，不从本 checkout 部署源码或认领全局 CLI。构建在隔离候选执行，不能替换生产目录的 dist。已有官方版本更新授权仍须核对实际 unit/binary 入口、版本、备份及回读，不从本文件的历史部署说明推定重启授权。

## 本机协作配置的维护位置

- 通用主控、开发、只读评审职责放默认 Role；只为本群独有职责保留覆盖。项目工作偏好、发布规程和回滚条件按对应仓库记忆执行，群、Bot 与目录绑定从运行配置读取，不在 Role 或仓库抄一份名单。
- 看板状态及索引卡维护只改管家的 `board guide`；Role 与巡检引用指南，不绑定历史卡片。增量派发沿用本机 `~/.local/bin/botmux-assign-next assign run`；真实 Bot 回合的来源校验与项目树同步都通过后，才切换为原生入口。未启用的项目不派发，恢复须由用户明确决定。

## 本机源码交付约定

- 本机 Botmux 源码修复在独立分支/worktree 验证，提交 deepcoldy/botmux 的公共上游 PR，等待维护者合入并官方发布。之后仅按有效更新授权使用官方版本；本地候选不替换生产二进制、不认领全局 CLI、不重启 fleet、不自行打发布 tag。隔离测试和本地 Role 配置修订不构成源码部署。需要实际交互验证时只使用不连接生产数据和凭据的隔离环境，如实说明未验证项。
- 当前有两个独立 checkout：/data00/home/wangchao.2048/botmux-upstream 为私有开发仓库；/data00/home/wangchao.2048/src/botmux-upstream 为公共 PR 候选仓库，已有 PR worktree 属于后者。两者 Git common-dir、远端和版本独立；不迁移、不整仓合并、不混入私有提交。所有候选（包括旧 worktree）沿本机 canonical LOCAL_OVERLAY.md 的本约定，不照上游文档示例部署生产。
- 文件编辑、测试和独立候选构建可并行；同机共享 Git 管理写、分支推送及 PR 创建/修订统一使用 /usr/bin/flock /data00/home/wangchao.2048/.botmux/data/locks/botmux-repository-handoff.lock 包住获准命令。取锁后复核仓库、远端、分支及最终提交，再完成本次交付与回读；需要连续多步时放同一锁区间。已有执行/未知结果先核对，不重复提交或创建 PR。锁不授予提交/推送/合并权限，不绕过钩子或分支保护。
- 该 flock 覆盖两套本机 checkout 的协作入口，不是 Botmux 自动合并/部署队列，也不能约束不使用入口的进程或其他主机。跨主机仍使用独立分支、远端非快进拒绝和平台 PR 校验；基线或 head 变化时重新核对受影响最终组合，不强推、不沿用旧评审。
- 正式版本更新与开发交付分开：多个事项的 PR 可并行等待；部署只选择含目标修复的一个官方版本、一个主责，核对当前版本和回滚依据后按更新授权执行，不让各 worktree 各自上线。普通重启或故障处置不从源码开发请求推定授权。
