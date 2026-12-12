# dsh-connector 归档：插件退场 SOP 的第三次执行

**日期**：2026-12-12　**分类**：plugin-dev
**背景**：`@omdp/dsh-connector` 是 omdp 仓库的「MCP + Skills 管理器」（Web UI 设置页）。
在 DSH 0.3.0-rc.1 上因 peer 声明最高只到 `<0.2.3-0` 被门禁拦下、设置页显示「异常」，
作者决定**停用并归档**，后续维护集中在 `@omdp/dsh-archived-sessions`。

**归档原因**：作者决定停用并归档，维护重心转向 `dsh-archived-sessions`（不是被 DSH 原生能力取代，
也不是崩溃——只是不再维护）。

---

## 本次与上两次的差异（重要）

前两次（vision-bridge、key-fallback）只涉及插件子目录 + 文档。本次多了一个**仓库根 `package.json`**
问题：它是 `@omdp/dsh-connector` 的「裸镜像」（`main` 指向 `./dsh-connector/index.js`），
用于 `dsh plugin add github:XJungit/omdp`（不带 `#path:`）的安装。connector 一移走，
**根清单就指向不存在的文件**，必须同步改指向唯一活跃插件 `dsh-archived-sessions`。

> ✅ 经验：归档一个插件前，先 `git grep` 这个包名在整个仓库（含根 `package.json`）的所有角色——
> 「发布清单 / 根镜像 / 测试脚本 / 文档示例」四类引用都要处理。

## 仓库侧执行清单

1. **源码迁移**：`git mv` 6 个跟踪文件到
   `archive/dsh-connector-0.3.11-2026-12-12T21-32-49/`，`git diff --cached -M` 全部 **R100**。
   开发期 `package-lock.json`（未跟踪）一并放入归档目录；`node_modules/` 删除（可重建）。
2. **根 `package.json` 裸镜像改指向** `@omdp/dsh-archived-sessions`：
   `main` / `exports` / `files` / `dsh.bundle.patch` / `dsh.client.inject` 全部换成 archived-sessions 的；
   去掉 connector 专用的 `dependencies.yaml`。
3. **发布流水线**：`.github/workflows/publish.yml` 的 `for dir in …` 只剩 `dsh-archived-sessions`；
   归档注释追加 connector；错误信息里的示例 tag 改为 `v0.3.13-dsh-archived-sessions`。
4. **门禁脚本**：`scripts/check-peer-gate.mjs` 的 `PLUGINS` 移除 connector，
   原位留注释（archive 路径 + 最后发行版 + 恢复方法）。
5. **文档**：根 `README.md`（中英目录树/插件章节/npm 示例/update/GitHub 安装/allowBuilds/发布示例/Conventions）、
   `AGENTS.md`（活跃列表 + 矩阵说明）、`docs/plugin-compatibility.md`（§2 改「已归档」、
   文件头、汇总表、门禁表、总体结论）、`docs/npm-publish.md`（活跃列表、tag 列表、远程安装、
   profile deps、更新命令、根包说明）、`archive/README.md`、`docs/DSH-plugin-quality-zh-discussion.md`。
6. **提交**：代码 + 配置 + 文档 + 本笔记一个提交。

## 消费端（desktop profile）

| 文件 | 处置 |
|---|---|
| `package.json` | `plugin_manager remove_bundle @omdp/dsh-connector` 处理 `dependencies`（bundles 里本来就没有） |
| `cordis.patch.yml` | **手工删 `- id: connector` 整段（8 行，含 `toolFilters.tinyfish` 配置）** —— 卸载包不会删配置行 |
| `pnpm-workspace.yaml` | 手工删 `allowBuilds` 里残留的 `'@omdp/dsh-connector': true` |
| `pnpm-lock.yaml` / `node_modules` | pnpm 重写，不手改 |

备份：`cordis.patch.yml.bak-connarch-*`、`pnpm-workspace.yaml.bak-connarch-*`、
`package.json.bak-dshmarket-*`（同一时段为 dshmarket 升级做的）。

> ⚠️ **第三次踩同一个坑**：`plugin_manager remove_bundle` 只动 `package.json` / `bundles` /
> lockfile / `node_modules`，**永远不碰 `cordis.patch.yml`**。每次退场都必须手工删配置段，
> 删完用真实 YAML 解析验证（本次 18 → 17 条，`has connector: false`）。
> 另外 `pnpm-workspace.yaml` 的 `allowBuilds` 也不会自动清——它不影响运行，但属于残留。

## 验证

- `git diff --cached --stat -M`：6 个 R100；
- `node --check scripts/check-peer-gate.mjs` + 矩阵（只剩 archived-sessions 时全绿）；
- workflow YAML `YAML.parse` 通过、`has dsh-key-fallback/connector: false`；
- profile：`dependencies` 无 connector、`node_modules/@omdp/` 只剩 archived-sessions、
  `cordis.patch.yml` 17 条无 connector、`pnpm-workspace.yaml` 无 connector。

## 可复用要点

1. **归档清单要包含根 `package.json` 裸镜像**——这是 monorepo 特有的隐藏引用。
2. `plugin_manager remove_bundle` + 手工 `cordis.patch.yml` + 手工 `allowBuilds` 是消费端三件套。
3. 归档文档保持「历史原文 + 顶部 blockquote 说明」，不要重写正文（避免破坏历史结论）。
4. 参考：`notes/2026-10-18/plugin-dev/vision-bridge-归档-插件退场SOP.md`、
   `notes/2026-11-16/plugin-dev/key-fallback-归档-插件退场SOP-第二次执行.md`。

## 相关文件

- 归档目录：`archive/dsh-connector-0.3.11-2026-12-12T21-32-49/`
- 兼容性记录：`docs/plugin-compatibility.md` §2
