# DSH `0.2.2-rc.1` 适配：门禁机制定型 + 三插件放行

日期：2026-11-09
涉及：`@omdp/dsh-connector` `0.3.10 → 0.3.11`、`@omdp/dsh-key-fallback` `3.3.3 → 3.3.4`、
`@omdp/dsh-archived-sessions` `0.3.11 → 0.3.12`

## 背景 / 问题

桌面端 DSH 升到 `0.2.2-rc.1`（`app.asar` 2026-11-04，213,202,918 B）后，插件管理页里
三个 `@omdp/*` 插件全部显示 **「已安装，与当前 dsh 不兼容」**，但卡片上又写着「已是最新」——
所以不是版本旧，是**声明面没覆盖新运行时**。

`dsh plugin add` 的报错把后果说得很明确：

```
dsh: warning: Plugin @omdp/dsh-connector@0.3.10 is incompatible with dsh 0.2.2-rc.1:
  requirements {"@deepseek-ai/dsh":">=0.2.0-rc.1 <0.2.1-0 || >=0.2.1-rc.1 <0.2.2-0"}.
  ...
dsh: it stays installed but profile startup denies it until you grant an exemption
     for those exact versions.
```

**关键点**：`it stays installed but profile startup denies it` —— 插件文件在盘上、
pnpm 认为装好了，但 DSH 每次启动都跳过它。表现就是功能整块消失（设置页标签不见、
路由 404），而且**重启永远解决不了**。

## 结论：门禁到底看什么（源码实证）

机制在 `dshmarket/lib/verify.js`（`peerGateAt`，约 228 行起）。判定顺序是**短路**的：

1. `if (facts.runtimeVersion === null) return null;`
   运行时版本探不到 ⇒ **门禁直接放行**。
   ⚠️ 这就是为什么用**普通 `node.exe`** 跑门禁会得到「全部 PASS」的假象——
   它解析不到 `@deepseek-ai/dsh-app-boot`，`runtimeVersion` 是 `null`。
   **必须用 Electron-as-node 才有真结果**：

   ```powershell
   $env:ELECTRON_RUN_AS_NODE = '1'
   Start-Process -FilePath 'D:\DeepSeek Harness\DeepSeek Harness.exe' -ArgumentList $script
   ```

2. 查 `compatibility.json` 里 `${name}@${version}` 的**精确版本豁免**（`dsh plugin allow-version`）。

3. **`if (manifest.engines?.dsh !== undefined)` ⇒ 只看它，`peerDependencies` 整个被忽略。**
   （非法类型则 `return null` 放行。）

4. 否则遍历 `peerDependencies`，**只挑 `isDshPeer(peer)` 的**：

   ```js
   const isDshPeer = (peer) => peer === '@deepseek-ai/dsh' || peer.startsWith('@deepseek-ai/dsh-');
   ```

   逐个用 `satisfiesRange(runtimeVersion, range, { includePrerelease: true })` 判，
   第一个不满足的就是被报出来的 `unmet`。

### 三个由此推出的硬结论

- **`@deepseek-ai/cordis` / `@deepseek-ai/schemastery` 根本不参与门禁**
  （名字没有 `dsh-` 前缀）。它们出现在「不兼容」提示里纯属误会；
  运行时确实升到了 `cordis 4.1.0` / `schemastery 3.19.0`，同步枚举只是**记录性**的，
  不放宽也不会被拦——但为了声明诚实还是补上了。
- **`package.json` 里的 `dsh.compatibility.dsh` 字段没人读**。
  `dsh-cost-meter` 写了它照样 PASS、`dsh-watcher` 完全没写也 PASS——
  真正的判据只有 `engines.dsh` 或 `peerDependencies`。
- **`engines.dsh` 是「独占开关」**：一旦写了，`peerDependencies` 立刻失效。
  不要为了「顺手加个引擎约束」而引入它。

## 核查过程（三层证据，均在本机跑出）

### 第 1 层：真实运行时下 `import()`

造一个隔离 profile（`dsh plugin --profile omdpcompat add …`），
先用 `allow-version` 拿到精确版本豁免把三个插件装进去，然后在
**0.2.2-rc.1 的 Node** 下逐个 `import()`：

| 插件 | 结果 | 导出集 |
|---|---|---|
| `@omdp/dsh-connector` | IMPORT OK | `[Config, apply, commandResolvable, inject, validateServer]` |
| `@omdp/dsh-key-fallback` | IMPORT OK | `[Config, apply, inject, name]` |
| `@omdp/dsh-archived-sessions` | IMPORT OK | `[apply, inject, name]` |

导出集与 `0.2.1` 时期完全一致，没有消失的符号。

### 第 2 层：真调 `apply()`

`import` 只证明模块能加载，不证明运行时契约成立。用一个 `Proxy` 造假 `ctx`
（未知 service 一律返回桩对象，`ctx.effect` / `ctx.on` / `ctx.get` 记账），
真实调用每个插件的 `apply()`：

| 插件 | 结果 | 观察到的行为 |
|---|---|---|
| `@omdp/dsh-connector` | APPLY OK | 1 次 `ctx.effect` |
| `@omdp/dsh-key-fallback` | APPLY OK | 2 次 `ctx.effect` |
| `@omdp/dsh-archived-sessions` | APPLY OK | 0 次 `ctx.effect` |

零 API 缺失抛错。`inject` 声明也都还在：
connector `["webServer","settings"]`、key-fallback `["llm","settings","webServer","credentials"]`、
archived-sessions `["webServer"]`。

### 第 3 层：门禁矩阵

`node scripts/check-peer-gate.mjs --verbose` **EXIT 0**：

- 放行：`0.2.0-rc.1` / `rc.2` / `rc.3` / `rc.9` / `0.2.0` / `0.2.1-rc.1` / `rc.2` / `rc.3` / `0.2.1` / **`0.2.2-rc.1`**
- 拦截：`0.2.1-alpha.1` / `alpha.5` / **`0.2.2-alpha.3`** / `0.2.2-0` / **`0.2.3-rc.1`** / `0.2.3-0` / `0.3.0-rc.1` / `0.1.7-*` / `0.1.6-alpha.1`

再用真门禁函数（Electron-as-node 下 `defaultHostRuntimeFacts` 拿到 `runtimeVersion = "0.2.2-rc.1"`）
判定仓库里的新声明：三个插件全 **PASS**。

## 改动内容

三个插件的 `@deepseek-ai/dsh*` peer 各追加第三段
`|| >=0.2.2-rc.1 <0.2.3-0`；`cordis` 补 `4.1.0`、`schemastery` 补 `3.19.0`。**代码零改动。**

`scripts/check-peer-gate.mjs` 的 `EXPECTED` 矩阵同步：`0.2.2-rc.1` 从 `block` 移到 `pass`，
`block` 里新增 `0.2.2-alpha.3` / `0.2.3-rc.1` / `0.2.3-0`（下一段上界的守门用例）。

## 可复用要点

1. **看到「已是最新」+「不兼容」并存 ⇒ 是声明面问题，不是版本问题**，
   升级插件本身没用，要改 `peerDependencies`。
2. **排查门禁必须用 Electron-as-node**，普通 `node` 会因 `runtimeVersion = null` 全线 PASS。
3. **只看 `@deepseek-ai/dsh` 和 `@deepseek-ai/dsh-*`**；`cordis` / `schemastery` 怎么改都不影响判定。
4. **`engines.dsh` 一旦出现会屏蔽 `peerDependencies`**，别混用。
5. **验证分三层**：`import()`（能加载）→ 真调 `apply()`（契约成立）→ 门禁矩阵（边界正确）。
   只做第一层容易漏掉「模块能进但 `apply` 里用了不存在的 service 方法」。
6. **隔离 profile 是好用的验证沙盒**：`dsh plugin --profile <name> add …` 会自动初始化，
   配合 `allow-version` 可以先装进去做真机测试，不碰主力 profile。
7. 上界**永远写 `<0.2.3-0`**，不是 `<0.2.3`——semver 里预发布排在正式版之前，
   写 `<0.2.3` 会把 `0.2.3-rc.1` 漏进来（`AGENTS.md` 规范 3）。
