# dsh-key-fallback 归档：插件退场 SOP 的第二次执行

**日期**：2026-11-16　**分类**：plugin-dev
**背景**：`@omdp/dsh-key-fallback` 是 omdp 仓库的「多 key API 池 + 自动轮换」插件，
从 2026-08 的 v1 一路迭代到 v3.3.4（历经 4 次 DSH peer 声明机制变更、双配置后端适配、
`credentials.resolve` 包装重写）。2026-11-16 决定**归档并从在跑的 desktop profile 卸载**。

**归档原因**：**需求消失——不再需要多 key 轮换**。
⚠️ 措辞纪律：**不是**被 DSH 原生能力取代（DSH 至今没有等价的多 key 池 / 轮换能力）。
仓库里曾出现过反向表述（v3.3.0 笔记误称「换 key 从未生效」），归档说明写错会误导后来人
以为「DSH 已经有了，所以插件没用了」——这两件事都不成立。

---

## 结论：退场 = 仓库侧 + 消费端，两侧都要做

只做仓库侧（`git mv` 进 `archive/`）**等于归档了一个仍在运行的插件**——
2026-10-18 退役 `dsh-vision-bridge` 时就踩过：仓库里已搬走，desktop profile 仍装它、
`bundles` 仍列它，DSH 照常加载。本次两侧都做了。

### 仓库侧（6 步）

1. **源码迁移**：`git mv dsh-key-fallback archive/dsh-key-fallback-3.3.4-2026-11-16T13-45-30`
   —— 命名 `<插件名>-<最后发布版本>-<时间戳>`。**迁移后 `git diff --cached -M --summary`
   应显示 7 个文件全是 100% rename**（本次实际如此：LICENSE / README.md / README.zh-CN.md /
   cordis.patch.yml / lib/client.js / lib/index.js / package.json）。
   > 💡 别用 `Get-Item.Length` 比字节数：`git cat-file -p | Out-String` 的数会带上
   > PowerShell 的行尾换算，和磁盘字节数天然不等（本次 head~28386 vs disk=28093）。
   > 看 `git diff --cached --stat -M` 的 `0 insertions / 0 deletions` 才是可靠判据。

2. **发布流水线**：`.github/workflows/publish.yml` 的 `for dir in …` 循环移除该目录；
   注释里的「活跃包清单」「归档不发布」说明与 tag 匹配失败时的示例 tag 同步更新。
   **漏了会让 CI 在 tag 推送时去发布一个不存在的目录。**

3. **门禁矩阵**：`scripts/check-peer-gate.mjs` 的 `PLUGINS` 移除该条目，
   并在原位留一行注释（archive 路径 + 最后发行版 + 「要复核就加回来」），
   比彻底删掉更利于后来人。`AGENTS.md` 里「三个插件」的表述同步改掉。

4. **仓库级文档**（本次共 5 个文件）：
   - `AGENTS.md` 头部「当前活跃」列表；
   - 根 `README.md`：目录树（中英各一处）、**插件章节（中英各一处整段删除）**、
     npm 依赖示例、`pnpm update` 示例、`dsh plugin add` 示例、`allowBuilds` 白名单、
     archive 树、Conventions 蓝本句 —— 本次根 README 有 **14 处**引用（vision-bridge 那次是 18 处）；
   - `docs/plugin-compatibility.md`：文件头活跃版本行、§4 整节改「已归档」+ blockquote、
     汇总对比表行、0.1.7 门禁影响表行、总体结论第 4/5 条；
   - `docs/npm-publish.md`：头部活动插件列表、tag 映射表、远程安装示例、
     profile deps 示例、更新命令、tag 示例、根包警告；
   - `archive/README.md`：新增该快照小节（归档日期 + 原因 + 保留价值 + 消费端清理记录）。

5. **不要动的**：`notes/**` 历史引用（改写 = 篡改历史）、npm 上已发布的版本
   （`@omdp/dsh-key-fallback@3.3.4` 等保留可安装，只是不再发新版）、
   `archive/key-fallback-*` 那 5 个**开发期**快照（性质不同，见 `archive/README.md`）。

6. **提交**：代码 + 配置 + 文档 + 笔记**一个提交**（`AGENTS.md` 规范 1/2）。

### 消费端（live profile）—— 本次的关键差异

profile 目录 `C:\Users\xj\.dsh\profiles\desktop` **不是 git 仓库**，没有 `git checkout` 可退。

| 文件 | 本次实际处置 |
|---|---|
| `package.json` | `dependencies` 与 `dsh.profile.bundles` 两处条目 —— **交给 `plugin_manager` 的 `remove_bundle` 一次做完**（见下） |
| `cordis.patch.yml` | 删掉 `- id: key-fallback` 整段（第 308–345 行，含 `providers.agnes` / `providers.sensenova` 两套池配置与 `keyRefs`） |
| `pnpm-workspace.yaml` | 无需改动（`allowBuilds` 里本来就没有它） |
| `pnpm-lock.yaml` / `node_modules/` | 不手改 —— pnpm 重写（本次由 `remove_bundle` 内部的 pnpm 完成） |

**本次最大的省事点：用 `plugin_manager remove_bundle` 代替手工编辑。**

```
plugin_manager(action="remove_bundle", target="@omdp/dsh-key-fallback")
→ {"stage":"remove","changed":true,"application":"applied",
   "packageResult":{"exitCode":0, "output":"dependencies:\n- @omdp/dsh-key-fallback 3.3.4\nDone in 1.3s using pnpm v11.28.5"}}
```

它自动完成：`package.json` 的 `dependencies` 条目、`dsh.profile.bundles` 条目、
`pnpm-lock.yaml` 重写、`node_modules` 摘除（`node_modules/@omdp/` 下只剩
connector 与 archived-sessions）。**但它不碰 `cordis.patch.yml`** —— 那一段必须手工删，
本次删完用真实 YAML 解析验证（`entries=18`、`has key-fallback: false`）。

> ⚠️ **`cordis.patch.yml` 里的 `!!js` 自定义标签**会让 `yaml.parse` 打
> `TAG_RESOLVE_FAILED` 警告（`!!js process.env.GITHUB_TOKEN` 等）——这是**预期**的，
> 不是本次改动引入的问题；判定标准是能否 parse 出条目数组，而不是有无 warning。

### 残留密钥清理（用户明确要求「两条密钥 + 标记文件全部删除」）

| 对象 | 位置 | 处置 |
|---|---|---|
| `key_fallback_agnes_key1` | `~/.dsh/.credentials.yaml` 的 `refs:` | 删除 |
| `key_fallback_sensenova_key1` | 同上 | 删除 |
| 迁移标记 | `~/.dsh/.key-fallback-migrated`（内容为 ISO 时间戳） | 删除文件 |

删完必须**重新解析 YAML 验证**（`refs=` 剩 9 条、`has key_fallback refs: 0`、
`records` 三段仍在），不能只看「行删掉了」——缩进/尾随空行错了会让整个凭证文件失效。

> 🔎 **容易被忽略的点**：`~/.dsh/backups/` 里有 **82 个 DSH 自动写下的凭证快照**
> （`credentials_2026-11-16T05-*_N`，每份是整份 `.credentials.yaml` 的拷贝），
> 全部含这两把 key 的**明文**。删 `refs` 只删了**当前生效**的那份。
> **本次决策：备份一律不动**（保留其他凭据的回滚历史）——因此「两条密钥已删除」的准确含义是
> 「不再是 DSH 解析的凭据」，不是「磁盘上再无明文」。报告里必须这样写清楚。

### 验证清单（本次实际执行）

- `git status`：7 个 rename + 文档改动，**无 `D` 删除记录**（说明是 move 不是 delete+add）；
- `git diff --cached --stat -M`：`7 files changed, 0 insertions(+), 0 deletions(-)`；
- `node --check scripts/check-peer-gate.mjs` → 0；`node scripts/check-peer-gate.mjs` → 两个活跃插件
  各 22 项「全部符合预期」，`exit 0`；
- profile 侧：`package.json` / `cordis.patch.yml` / `pnpm-workspace.yaml` /
  `.credentials.yaml` / `.env` 全部 `clean`，`pnpm-lock.yaml` 零命中，
  `node_modules/@omdp/` 已无该包；
- 复核**排除 `*.bak*`** —— 否则会把备份里的旧引用误报成「没清干净」。

---

## 可复用要点

1. **退场的完整定义是「仓库 + 消费端」两侧**。只 `git mv` 不清理 profile，插件照旧运行。
2. **优先用 `plugin_manager remove_bundle` 做消费端卸载**：它把 `dependencies` /
   `bundles` / lockfile / `node_modules` 一次处理干净，且内部用 profile 对应的 pnpm；
   手工改 `package.json` 再 `pnpm remove` 容易漏 `bundles` 那一条。
3. **`cordis.patch.yml` 永远要手工处理**：卸载包不会自动删配置段，残留段会让 loader
   找不到模块（更糟的是配置里的密钥引用仍在）。
4. **删密钥后必须重解析 YAML**，不要只看文本行。
5. **归档理由要写「需求消失」而不是「被原生取代」**，除非真的做过能力对照。
6. 大段删文档用**行锚点定位**（`StartsWith` 找 section 标题、校验前后围栏/分隔线），
   比把整段原文抄进脚本稳；小段精确替换用 here-string + **命中数断言**。
7. ⚠️ PowerShell 里 `-notlike '#### \`@omdp/...\`*'` 这类比较会踩**通配符**语义
   （反引号被当转义、`` ` `` 与 `*` 都被通配符化），锚点判断一律用 `.StartsWith()` / `-eq`。

## 相关文件与命令

- SOP 母版：`notes/2026-10-18/plugin-dev/vision-bridge-归档-插件退场SOP.md`
- 卸载踩坑：`notes/2026-09-30/debug/卸载插件失败-ERR_PNPM_UNUSED_PATCH与补丁共存亡.md`
- 文档批量改写：`notes/2026-10-18/tooling/文档批量改写-行尾CRLF自适应替换.md`
- 本次归档目录：`archive/dsh-key-fallback-3.3.4-2026-11-16T13-45-30/`
