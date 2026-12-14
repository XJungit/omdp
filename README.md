# omdp — only my DSH plugins

**🌐 语言 / Language：** [**中文**](#zh) · [English](#english)

---

<a id="english"></a>

## English

A single GitHub repo that collects all of my [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH) plugins as a **monorepo**. Each plugin lives in its own subdirectory and is an independently installable DSH bundle, published to npm on every `v*` tag.

### Layout

```
omdp/
├── README.md            # this file
├── package.json         # root manifest — keeps bare-git installs functional (see below)
├── dsh-archived-sessions/ # archived-session manager (fork of @muwinds, DSH 0.2.0-rc.1 → 0.3.0-rc.1)
│   ├── lib/index.js     # host half (ESM)
│   ├── lib/client.js    # client half (Web UI settings tab)
│   ├── cordis.patch.yml # bundle activation row
│   ├── package.json
│   └── README.md
├── archive/             # archived plugins retained for historical reference
│   ├── dsh-gitbash-win/
│   ├── resume-stream/                    # @omdp/dsh-resume-stream v1.0.14; standalone repo deleted 2026-12-14
│   ├── key-fallback-*/                  # dsh-key-fallback version snapshots & design drafts
│   ├── dsh-key-fallback-3.3.4-2026-11-16T13-45-30/  # archived 2026-11-16 (was the active key-rotation plugin)
│   ├── dsh-connector-0.3.11-2026-12-12T21-32-49/    # archived 2026-12-12 (was the active MCP + skills plugin)
│   ├── dsh-vision-bridge-*/              # archived 2026-10-18 (was an active vision plugin)
│   └── README.md
├── notes/               # development lessons & notes (三层：notes/<date>/<category>/)
├── docs/                # research notes, compatibility matrix, publish guide
└── <future plugins>/    # each its own subdirectory + package.json
```

### Plugins

#### `@omdp/dsh-archived-sessions` — archived-session manager (`v0.3.13`)

Fork of [`@muwinds/dsh-archived-sessions`](https://github.com/MuWinds/dsh-archived-sessions) 0.2.0, adapted for **DSH 0.2.0-rc.1 → 0.3.0-rc.1** (since 0.3.9 via the triple range, four segments since 0.3.13; the earlier **0.1.5-rc.1 → 0.1.7-rc.2** line was supported through 0.3.8 but is no longer declared) — upstream is unmaintained and broken on 0.1.5+ (`sessionPersistence.list()` returns snapshots, `locate()` was removed). Adds **Settings → 归档会话管理**, coexisting with the native archived-sessions page introduced in DSH 0.1.6:

- List archived sessions with title / ID / workspace / disk usage / running state;
- **Release** (释放): move a session out of the archive set (no data deleted);
- **Delete** (删除): delete the session directory + **broadcast `api-session/removed`** + prune the archive id + release the workspace accounting slot (two-step confirm);
- **Tree delete**: deleting a main session also deletes its `parentSession` subtree (fixes upstream issue #2 — orphan subagents);
- **Orphan sweep**: scan and clean leftover subagent dirs whose parent session is already gone (same 4-step teardown as Delete since 0.3.10);
- Deletion safety: refuses to delete any path whose directory name is not a session dir (`session-<uuid>` or bare UUID); deletion is **dual-era** since 0.3.6 — it prefers `ctx.shell.resolve()` → `execute()` → `await result()` on DSH 0.1.7+, and falls back to `resolve()` → `run()` on ≤0.1.6, so one build deletes across the whole line. (0.3.5 only called `execute()` — which fixed 0.1.7 but silently broke rc.x, where `run()` is the only method; 0.3.4 had the mirror-image bug. Verified by unpacking each `@deepseek-ai/dsh-shell` tarball's `lib/types/index.d.ts`.)
- **0.3.10 — deleted archived sessions reappeared in the chat list**: archiving is only a **visibility mask** in DSH (it never filters the host list; `dsh-session-query` has zero `archiv*` references), so the client row survives in `manager.summaries` and merely gets *hidden*. The old code only removed the archive id — lifting the mask made the surviving row visible again (and clicking it failed with `session/not-found`), because the only removal notice it ever emitted came incidentally from `entry.detach()`'s `session/disposed → api-session/removed`, which **only fires for a live session**. 0.3.10 emits `api-session/removed` explicitly on every delete path (wrapped in try/catch — cordis `emit` is synchronous and uncontained, so a throwing third-party listener must not abort a completed delete), releases the workspace `sessionIds` accounting slot via `entity.detachSession()` (DSH keeps archived ids accounted **by design**, and never forgets them), and stops ignoring `location.found === false` (the old code `rm -rf`'d a guessed path, which always failed and left the archive id stuck forever). Client side: the component never received `ctx` (it read free variables and swallowed the `ReferenceError` in a silent `try/catch`), so its refresh was **dead code**. Verified with an A/B run on a scratch `DSH_HOME` against a **non-live** archived session: old = **0** removal events + accounting leaked; new = **1** event + accounting released.
- Declared DSH support (0.3.6), then **switched to a triple range in 0.3.9** — the `@deepseek-ai/dsh` peer is now `>=0.2.0-rc.1 <0.2.1-0`, so `0.2.0-rc.2` / later rc builds / the stable `0.2.0` all pass without a republish. Earlier: (0.3.7) rc.2 added to the enumeration — zero code changes, verified by the byte-identical `dsh-shell` diff and a live end-to-end delete test on a scratch `dsh@0.1.7-rc.2` profile; (0.3.8) **0.2.0-rc.1** added — verified by a full `lib/` SHA1 diff (`dsh-shell` byte-identical; `dsh-session`'s changes additive-only, new `ToolCallRecovery` exports, no removals), gate execution on 0.2.0-rc.1, and a live sandbox assembly. ⚠️ The `0.1.7` line is no longer declared as of 0.3.9 — install **0.3.8** if you need it there.

- **DSH 0.3.0 support (v0.3.13)** — the `@deepseek-ai/dsh` peer gained the **fourth triple segment** `>=0.2.0-rc.1 <0.2.1-0 || >=0.2.1-rc.1 <0.2.2-0 || >=0.2.2-rc.1 <0.2.3-0 || >=0.3.0-rc.1 <0.3.1-0`; `cordis` gained `4.2.0`. **One code adaptation**: `removeFromArchiveSet()` now prefers the public `workspaceRegistry.unarchiveSession()` (available since 0.2.3) because `setState` is private in 0.3.0 and bypasses the registry's serialized write chain; older runtimes keep the direct-state fallback. Verified with the real `evaluatePluginCompatibility` gate (26/26 matrix) plus a per-service contract check of everything this plugin consumes.
- **DSH 0.2.2 support (v0.3.12)** — the `@deepseek-ai/dsh` peer gained the **third triple segment** `>=0.2.0-rc.1 <0.2.1-0 || >=0.2.1-rc.1 <0.2.2-0 || >=0.2.2-rc.1 <0.2.3-0`; `cordis` gained `4.1.0`. **Zero code changes.**
- **DSH `0.2.1` support (v0.3.11)** — the `@deepseek-ai/dsh` peer gained the **second triple segment** `>=0.2.0-rc.1 <0.2.1-0 || >=0.2.1-rc.1 <0.2.2-0`; `cordis` gained `4.0.5`. **Zero code changes.** The `api-session/removed` chain this plugin relies on (the 0.3.10 fix) now runs through the new `dsh-api-remote-access` service, which short-circuits to ALLOW for the profile owner — and the desktop profile is the owner.

```jsonc
"dependencies": { "@omdp/dsh-archived-sessions": "^0.3.13" }
```

### Installing from npm (recommended)

All active plugins are published to **npm** automatically by GitHub Actions on every `v*` tag. This is the **preferred** install path — it avoids the git-`#path:` normalization, cross-resolution, and `allowBuilds` friction that GitHub installs cause (see the history in `docs/npm-publish.md`).

```jsonc
// ~/.dsh/profiles/<name>/package.json — you can use one or mix-and-match
"dependencies": {
  "@omdp/dsh-archived-sessions": "^0.3.13"
}
```

```sh
cd ~/.dsh/profiles/<name>
pnpm install
```

Updating is a standard `pnpm update`:

```sh
cd ~/.dsh/profiles/<name>
pnpm update @omdp/dsh-archived-sessions
```

### Remote installs from GitHub (alternative)

Each active plugin is a standalone npm package in its own subdirectory, so it can also be installed straight from GitHub without a local checkout:

```sh
dsh plugin --profile web add github:XJungit/omdp#path:dsh-archived-sessions
```

> **Command availability** — the `dsh plugin add` commands above assume `dsh` is on your `PATH`. If you run DSH via `npx` per the official docs (no global `dsh` command), those lines fail with `command not found: dsh` — prefix each line with `npx @deepseek-ai/dsh` instead (no `dsh` on PATH required).

The `#path:<subdir>` selector tells pnpm which workspace subdirectory to install (it resolves to that subpackage's `package.json`, not the repo root).

**pnpm ≥10 build-script gate.** A git install fetches *sources*, and pnpm refuses to run a git dependency's `prepare`/build scripts until explicitly allowed — the first `add` fails until you whitelist it in the profile's `pnpm-workspace.yaml`:

```yaml
allowBuilds:
  '@omdp/dsh-archived-sessions': true
```

Then re-run the `add`. (These plugins are plain JavaScript with no build step, so the whitelist is the only hurdle — no `prepare` script is needed. See the official [publish.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/publish.md) for the full "build-script catch".) Treat the allowance as permission to run the package's code at install time; for untrusted sources, pin a commit (`github:XJungit/omdp#<sha>&path:<subdir>`).

The same monorepo layout is used by other DSH plugin collections, e.g. [zhu1090093659/dsh-web-ui](https://github.com/zhu1090093659/dsh-web-ui).

### Releasing a new version (GitHub Actions)

1. Bump `version` in the subdirectory's `package.json` (only the one(s) you touched).
2. Commit, then tag and push — the tag **selects which package is published**, so it must be
   `<version>-<plugin>` with the version you just bumped:
   ```sh
   git tag v0.3.13-dsh-archived-sessions
   git push origin master && git push origin v0.3.13-dsh-archived-sessions
   ```
3. `.github/workflows/publish.yml` publishes **that one package** to npm with provenance (an already-published version is a no-op — a skip message is printed). A tag that matches no active package fails the job rather than publishing something else.
4. Update your profile: `pnpm update @omdp/<plugin>`.

See [`docs/npm-publish.md`](docs/npm-publish.md) for the full setup (npm token, GitHub Secret, troubleshooting) and [`docs/plugin-compatibility.md`](docs/plugin-compatibility.md) for the crash-resistance matrix.

### Historical: GitHub and local-link installs

GitHub installs (`dsh plugin add github:XJungit/omdp#path:<plugin>`) worked but hit network/TLS friction (e.g. `UNABLE_TO_VERIFY_LEAF_SIGNATURE`) and pnpm's git-`#path:` normalization on `update` (which dropped the `#path:` spec and could cross-resolve both packages to the repo root). A one-shot repair script (`~/.dsh/profiles/web/update-omdp.ps1`) handled those, but npm installs make all of that unnecessary.

Local `link:` installs (`"@omdp/<plugin>": "link:<abs-path>/omdp/<plugin>"`) still work: `pnpm install` creates a junction so the running plugin **is** the repo source, and updating = edit/pull + restart. They remain a good choice during active development.

### Conventions

- Every plugin subdirectory is a standalone npm package with a `dsh.bundle` (and optionally `dsh.client`) manifest.
- Package names are scoped under `@omdp/` to avoid colliding with upstream `dsh-*` packages on npm.
- Plugins in this repo are plain JavaScript (no build step), so both local-link and GitHub installs work without a compile stage.
- **Installing locally is preferred** during development: add `"@omdp/<plugin>": "link:<abs-path>/omdp/<plugin>"` to the profile's `dependencies` and run `pnpm install` — the plugin loads straight from the repo and updates with a restart.
- New plugins should be modelled on the existing active plugin (archived-sessions) rather than on a skeleton — the real plugins are the living templates (the `archive/` snapshots remain useful reference for full-featured designs).
- **Doc discipline** — any plugin update (source / config / version) must keep the root README, the plugin's own README, and the `docs/` files in sync; lessons learned during development go into `notes/<date>/<category>/` (see [AGENTS.md](AGENTS.md) 规范 2).

### Docs index

| Doc | What it covers |
|---|---|
| [`docs/npm-publish.md`](docs/npm-publish.md) | npm publishing pipeline, why npm over GitHub installs, release flow |
| [`docs/plugin-compatibility.md`](docs/plugin-compatibility.md) | crash-resistance matrix per plugin against DSH updates |
| [`docs/AI-DSH-plugin-quality.md`](docs/AI-DSH-plugin-quality.md) | community research: why AI-written DSH plugins break, and defensive practices |
| [`docs/DSH-plugin-quality-zh-discussion.md`](docs/DSH-plugin-quality-zh-discussion.md) | Chinese write-up of the same research + omdp practice |
| [`docs/dsh-drag-and-drop-troubleshooting.md`](docs/dsh-drag-and-drop-troubleshooting.md) | troubleshooting record for the `dsh-drag-and-drop` plugin (Windows/Chinese) |
| [`notes/README.md`](notes/README.md) | development lessons & notes index (`notes/<date>/<category>/`) — see [AGENTS.md](AGENTS.md) 规范 2 |

---

<a id="zh"></a>

## 中文版

一个把作者全部 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）插件收进单一 GitHub 仓库的 **monorepo**。每个插件各自独立子目录，是可直接安装的 DSH bundle，并在每次打 `v*` tag 时自动发布到 npm。

### 目录结构

```
omdp/
├── README.md            # 本文件
├── package.json         # 根清单——保证 bare-git 安装可用（见下文）
├── dsh-archived-sessions/ # 归档会话管理（fork @muwinds，适配 DSH 0.2.0-rc.1 → 0.3.0-rc.1）
│   ├── lib/index.js     # host 半区（ESM）
│   ├── lib/client.js    # client 半区（Web UI 设置页）
│   ├── cordis.patch.yml # bundle 激活行
│   ├── package.json
│   └── README.md
├── archive/             # 已归档插件，留作历史参考
│   ├── dsh-gitbash-win/
│   ├── resume-stream/                    # @omdp/dsh-resume-stream v1.0.14；原独立仓库 2026-12-14 删除并归档
│   ├── key-fallback-*/                  # dsh-key-fallback 各版本快照与设计草案
│   ├── dsh-key-fallback-3.3.4-2026-11-16T13-45-30/  # 2026-11-16 起归档（原为活跃多 key 轮换插件）
│   ├── dsh-connector-0.3.11-2026-12-12T21-32-49/    # 2026-12-12 起归档（原为活跃 MCP + Skills 插件）
│   ├── dsh-vision-bridge-*/              # 2026-10-18 起归档（原为活跃视觉插件）
│   └── README.md
├── notes/               # 开发教训与笔记（三层：notes/<date>/<category>/）
├── docs/                # 研究笔记、兼容性矩阵、发布指南
└── <未来插件>/          # 每个插件一个子目录 + package.json
```

### 插件

#### `@omdp/dsh-archived-sessions` — 归档会话管理（`v0.3.13`）

fork 自 [`@muwinds/dsh-archived-sessions`](https://github.com/MuWinds/dsh-archived-sessions) 0.2.0，适配 **DSH 0.2.0-rc.1 → 0.3.0-rc.1**（0.3.9 起用三元组区间声明、0.3.13 起为四段；更早的 **0.1.5-rc.1 → 0.1.7-rc.2** 线支持到 0.3.8，现已不再声明）（上游已不维护，且在 0.1.5+ 下损坏：`sessionPersistence.list()` 返回快照、`locate()` 被移除）。新增 **设置 → 归档会话管理**，与 DSH 0.1.6 起内置的原生「已归档会话」页共存：

- 列表显示归档会话的标题 / ID / 工作区 / 磁盘占用 / 运行状态；
- **释放**：把会话移出归档集合（不删数据）；
- **删除**：删会话目录 + **广播 `api-session/removed`** + 移除归档标记 + 释放工作区记账槽（两步确认）；
- **按树删除**：删主会话时连同其 `parentSession` 子树一起删（修复上游 issue #2——孤儿子代理）；
- **孤儿清理**：扫描并清理「父会话已删除、自己还在盘上」的残留子会话目录（自 0.3.10 起与删除走同一套四步收尾）；
- 删除安全：目录名不是会话目录（`session-<uuid>` 或裸 UUID）一律拒绝删除；删除自 0.3.6 起**双时代自适应**——DSH 0.1.7+ 走 `ctx.shell.resolve()` → `execute()` → `await result()`，`≤0.1.6` 回退 `resolve()` → `run()`，一份构建覆盖整条版本线。（0.3.5 只调 `execute()`：修好了 0.1.7 却让 rc.x **静默失效**——那里只有 `run()`；0.3.4 则恰好相反。依据：逐版解包 `@deepseek-ai/dsh-shell` 的 `lib/types/index.d.ts`。）
- **0.3.10——「删掉的归档会话又回到对话列表」**：归档在 DSH 里**只是可见性遮罩**（从不参与列表过滤，`dsh-session-query` 全库 0 处 `archiv*`），客户端行一直留在 `manager.summaries` 里、**只是被遮住**。旧代码删除时只摘归档 id——遮罩一撤，幸存的行立刻重新可见（点进去报 `session/not-found`）；它唯一的客户端通知来自 `entry.detach()` 顺带触发的 `session/disposed → api-session/removed`，而这条链**只在会话仍 live 时存在**。0.3.10 在每条删除路径上**显式**广播 `api-session/removed`（包 try/catch——cordis 的 `emit` 同步且不隔离，第三方监听器抛错不能把已完成的删除变成报错），并经 `entity.detachSession()` 释放工作区 `sessionIds` 记账（DSH **故意**保留归档会话的记账，且从不遗忘），同时不再忽略 `location.found === false`（旧代码拿猜测路径去 `rm -rf`，必然失败且让归档 id 永久卡住）。客户端侧：组件原本拿不到 `ctx`（读的是自由变量，`ReferenceError` 被静默 `try/catch` 吞掉），刷新逻辑一直是**死代码**。验证方式是在 scratch `DSH_HOME` 上对**非 live 的归档会话**做 A/B：旧代码 **0** 个移除事件 + 记账泄漏；新代码 **1** 个事件 + 记账已释放。
- 声明 DSH 版本支持（0.3.6），**0.3.9 起改用三元组区间**——`@deepseek-ai/dsh` peer 现为 `>=0.2.0-rc.1 <0.2.1-0`，`0.2.0-rc.2` / 后续同三元组 rc / 正式版 `0.2.0` 都不必重发包即可通过。（0.3.7）追加 `0.1.7-rc.2`——代码零改动，依据 `dsh-shell` 逐字节零变化 diff + scratch `dsh@0.1.7-rc.2` profile **真机删除全链路实测**；（0.3.8）追加 `0.2.0-rc.1`——依据全量 `lib/` SHA1 diff（`dsh-shell` 逐字节一致；`dsh-session` 的 5 个变化文件为**附加式**新增 `ToolCallRecovery` 等导出、既有导出零删除）+ 0.2.0-rc.1 门禁放行 + 沙箱真机装配入树。⚠️ `0.1.7` 线自 0.3.9 起不再声明，需要它请装 **0.3.8**。

- **支持 DSH `0.3.0`（v0.3.13）** —— `@deepseek-ai/dsh` peer 新增**第四段三元组区间** `>=0.2.0-rc.1 <0.2.1-0 || >=0.2.1-rc.1 <0.2.2-0 || >=0.2.2-rc.1 <0.2.3-0 || >=0.3.0-rc.1 <0.3.1-0`；`cordis` 追加 `4.2.0`。**一处代码适配**：`removeFromArchiveSet()` 优先调用 0.2.3+ 的公开 `workspaceRegistry.unarchiveSession()`（0.3.0 里 `setState` 是 private 且绕过串行写链），旧运行时保留直接写 state 的回退。已用真门禁 `evaluatePluginCompatibility` 跑满矩阵（26/26），并逐服务核对了本插件消费的全部接口。
- **支持 DSH `0.2.2`（v0.3.12）** —— `@deepseek-ai/dsh` peer 新增**第三段三元组区间** `>=0.2.0-rc.1 <0.2.1-0 || >=0.2.1-rc.1 <0.2.2-0 || >=0.2.2-rc.1 <0.2.3-0`；`cordis` 追加 `4.1.0`。**代码零改动。**
- **支持 DSH `0.2.1`（v0.3.11）** —— `@deepseek-ai/dsh` peer 新增**第二段三元组区间** `>=0.2.0-rc.1 <0.2.1-0 || >=0.2.1-rc.1 <0.2.2-0`；`cordis` 追加 `4.0.5`。**代码零改动。** 本插件依赖的 `api-session/removed` 链路（0.3.10 修复）在 0.2.1 上改由新的 `dsh-api-remote-access` 服务把关，而该服务对 profile owner 直接短路放行（桌面 profile 即 owner）。

```jsonc
"dependencies": { "@omdp/dsh-archived-sessions": "^0.3.13" }
```

### 从 npm 安装（推荐）

所有活跃插件都会由 GitHub Actions 在每次打 `v*` tag 时自动发布到 **npm**。这是**首选**安装路径——绕开 GitHub 安装带来的 git-`#path:` 规范化、交叉解析与 `allowBuilds` 摩擦（历史详见 `docs/npm-publish.md`）。

```jsonc
// ~/.dsh/profiles/<name>/package.json —— 可用其一或自由组合
"dependencies": {
  "@omdp/dsh-archived-sessions": "^0.3.13"
}
```

```sh
cd ~/.dsh/profiles/<name>
pnpm install
```

升级就是标准的 `pnpm update`：

```sh
cd ~/.dsh/profiles/<name>
pnpm update @omdp/dsh-archived-sessions
```

### 从 GitHub 远程安装（备选）

每个活跃插件都是独立子目录里的独立 npm 包，因此也能不经过本地 checkout、直接从 GitHub 安装：

```sh
dsh plugin --profile web add github:XJungit/omdp#path:dsh-archived-sessions
```

> **安装命令前提**：上面的 `dsh plugin add` 假设 `dsh` 已在 PATH。若你是按官方文档用 `npx` 运行 dsh（没有全局 `dsh` 命令），这几行会报 `command not found: dsh` —— 每行前面加 `npx @deepseek-ai/dsh` 即可（不要求 `dsh` 在 PATH）。

`#path:<子目录>` 选择器告诉 pnpm 安装哪个 workspace 子目录（解析到该子包的 `package.json`，而不是仓库根）。

**pnpm ≥10 构建脚本门禁。** git 安装拉取的是*源码*，pnpm 默认拒绝运行 git 依赖的 `prepare`/构建脚本，直到显式放行——首次 `add` 会失败，需要先在 profile 的 `pnpm-workspace.yaml` 里白名单：

```yaml
allowBuilds:
  '@omdp/dsh-archived-sessions': true
```

然后重新执行 `add`。（这些插件是纯 JavaScript、无构建步骤，所以白名单是唯一障碍——不需要 `prepare` 脚本。官方 [publish.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/publish.md) 有完整的"构建脚本坑"说明。）放行等于允许在安装时运行该包的代码；对不可信来源，请固定到具体 commit（`github:XJungit/omdp#<sha>&path:<子目录>`）。

其他 DSH 插件集合也采用同样的 monorepo 布局，例如 [zhu1090093659/dsh-web-ui](https://github.com/zhu1090093659/dsh-web-ui)。

### 发布新版本（GitHub Actions）

1. 在子目录的 `package.json` 里 bump `version`（只 bump 你动过的）。
2. 提交，然后打 tag 并推送——**tag 决定发哪个包**，所以要写成 `<version>-<plugin>`，
   且 version 就是刚 bump 的那个：
   ```sh
   git tag v0.3.13-dsh-archived-sessions
   git push origin master && git push origin v0.3.13-dsh-archived-sessions
   ```
3. `.github/workflows/publish.yml` **只发布该 tag 指名的那个包**到 npm（带 provenance；已发布的版本重复发布是 no-op，会打印 skip 信息）。tag 匹配不上任何活跃包时 job 直接失败，不会误发别的包。
4. 更新你的 profile：`pnpm update @omdp/<plugin>`。

完整配置（npm token、GitHub Secret、排障）见 [`docs/npm-publish.md`](docs/npm-publish.md)；抗崩溃矩阵见 [`docs/plugin-compatibility.md`](docs/plugin-compatibility.md)。

### 历史：GitHub 与本地 link 安装

GitHub 安装（`dsh plugin add github:XJungit/omdp#path:<插件>`）能用，但会撞上网络/TLS 摩擦（如 `UNABLE_TO_VERIFY_LEAF_SIGNATURE`），以及 pnpm 在 `update` 时的 git-`#path:` 规范化问题（会丢 `#path:` 片段，甚至可能把两个包都交叉解析到仓库根）。当时用一次性修复脚本（`~/.dsh/profiles/web/update-omdp.ps1`）兜底，但 npm 安装让这一切都不再必要。

本地 `link:` 安装（`"@omdp/<插件>": "link:<绝对路径>/omdp/<插件>"`）依然可用：`pnpm install` 会创建 junction，让运行中的插件**就是**仓库源码，更新 = 改代码/拉取 + 重启。开发活跃期仍是好选择。

### 约定

- 每个插件子目录都是独立 npm 包，带 `dsh.bundle`（可选 `dsh.client`）清单。
- 包名统一挂在 `@omdp/` 作用域下，避免与上游 `dsh-*` 包在 npm 上撞名。
- 仓库里的插件都是纯 JavaScript（无构建步骤），所以本地 link 与 GitHub 安装都不需要编译环节。
- 开发期**优先本地安装**：把 `"@omdp/<插件>": "link:<绝对路径>/omdp/<插件>"` 加进 profile 的 `dependencies`，跑 `pnpm install` —— 插件直接从仓库加载，改完重启即生效。
- 新插件应以现有活跃插件（archived-sessions）为蓝本，而不是复制模板——真实插件就是活的模板（`archive/` 里的归档快照仍是完整设计的参考）。
- **文档纪律**：插件有任何更新（源码/配置/版本）时，必须同步更新根 README、对应插件 README、docs/ 相关文档；开发中产生的教训/经验主动写入 `notes/<date>/<category>/`（详见 [AGENTS.md](AGENTS.md) 规范 2）。

### 文档索引

| 文档 | 内容 |
|---|---|
| [`docs/npm-publish.md`](docs/npm-publish.md) | npm 发布管线、为什么选 npm 而非 GitHub 安装、发布流程 |
| [`docs/plugin-compatibility.md`](docs/plugin-compatibility.md) | 各插件对 DSH 更新的抗崩溃矩阵 |
| [`docs/AI-DSH-plugin-quality.md`](docs/AI-DSH-plugin-quality.md) | 社区研究：为什么 AI 写的 DSH 插件会坏，以及防御性实践 |
| [`docs/DSH-plugin-quality-zh-discussion.md`](docs/DSH-plugin-quality-zh-discussion.md) | 同一研究的中文版 + omdp 实践 |
| [`docs/dsh-drag-and-drop-troubleshooting.md`](docs/dsh-drag-and-drop-troubleshooting.md) | `dsh-drag-and-drop` 插件排障记录（Windows/中文） |
| [`notes/README.md`](notes/README.md) | 开发教训与笔记索引（`notes/<date>/<category>/`）——见 [AGENTS.md](AGENTS.md) 规范 2 |
