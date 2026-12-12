# DSH 0.3.0-rc.1 适配：@omdp/dsh-archived-sessions 0.3.13

**日期**：2026-12-12　**分类**：dsh-compat
**背景**：桌面端从 DSH 0.2.x 升到 `0.3.0-rc.1` 后，`@omdp/dsh-archived-sessions@0.3.12` 因
peer 声明最高只到 `<0.2.3-0` 被门禁拦下（插件页显示「异常」）。本次核查后补第四段区间并发版
`0.3.13`。

## 结论先行

- **不会崩溃**：本插件消费的 Host 服务在 `0.3.0-rc.1` 上全部保留。
- **一处代码适配**：`removeFromArchiveSet()` 改为优先调用 `workspaceRegistry.unarchiveSession()`
  （0.2.3+ 的公开方法），因为 0.3.0 里 `setState` 变成 **TS private** 且绕过注册表的串行写链。
- **一处已知降级**：客户端 `ctx.sessions.refresh()` 在 0.3.0 已被移除；插件原本就
  feature-detect + 静默 no-op，主路径 `api-session/removed` 不受影响。
- 版本号 `0.3.12 → 0.3.13`；peer 新增 `>=0.3.0-rc.1 <0.3.1-0`；`cordis` 枚举追加 `4.2.0`。

## 核查方法（可复用）

### 1. 跑「真门禁函数」而不是只看 semver

`scripts/check-peer-gate.mjs` 在普通 Node 下找不到 `@deepseek-ai/dsh-app-boot`（在 app.asar 里），
会退回 semver 谓词。要跑真函数，用**运行中的 Electron 运行时 + NODE_PATH 指向 asar 的
node_modules**：

```powershell
$start = [System.Diagnostics.ProcessStartInfo]::new($env:DSH_NODE_EXECUTABLE)
$start.ArgumentList.Add('D:\WorkSpace\omdp\scripts\check-peer-gate.mjs')
$start.Environment['ELECTRON_RUN_AS_NODE'] = '1'
$start.Environment['NODE_PATH'] = 'D:\DeepSeek Harness\resources\app.asar\dsh\node_modules'
# RedirectStandardOutput/Error + UTF8，然后 Start
```

输出首行会写「判定模式：真门禁函数（@deepseek-ai/dsh-app-boot）」。本次 26/26 符合预期。

### 2. 用 `cordis_inspect` 的 `Service.listService` 逐服务核对

`cordis_inspect({ platform: 'host', provider: 'Service', method: 'listService', input: { service: 'xxx' } })`
会返回该服务的**精确签名 + 引用到的类型声明**。比读 `.d.ts` 更直接，也比猜可靠。
客户端侧用 `platform: 'client'` 的同一个 provider 查 `slots` / `sessions` / `workspaces` / `timer`。

### 3. 安装目录源码对照

ASAR 里的包可以用 `read` 工具直接读（路径形如
`D:\DeepSeek Harness\resources\app.asar\dsh\node_modules\@deepseek-ai\<pkg>\src\*.ts`）；
列目录要用 `ELECTRON_RUN_AS_NODE=1` 的运行时 + `fs.readdirSync`，普通 PowerShell/Node 不行。

## 0.3.0 上的具体差异

| 项 | 0.2.x | 0.3.0-rc.1 | 影响 |
|---|---|---|---|
| `workspaceRegistry.setState` | 可调用 | **private**（运行时仍在，但绕过串行写链） | 改用公开 `unarchiveSession()` |
| `workspaceRegistry.unarchiveSession` | 无 | **新增** | 新代码路径 |
| `shell.run` | ≤0.1.6 有 | 移除（只有 `resolve`/`execute`） | 0.3.6 的双时代探测已覆盖 |
| client `ctx.sessions.refresh()` | 有 | **移除** | 插件原本静默 no-op；主路径不受影响 |
| `sessionPersistence.list()` | `{header, sizeBytes}` | 同 | 无 |
| `sessionQuery.readTitleSnapshots` / `readSession` | 有 | 同 | 无 |
| `fs.resolve/stat/listDir/processPath` | 有 | 同 | 无 |
| `sandboxPolicy.resolve({mode})` | 有 | 同 | 无 |
| `webServer.register({kind,path,handler})` | 有 | 同 | 无 |
| `api-session/removed` | 在 remote-events 白名单 | 仍在 | 无 |
| `cordis` | 4.0.x / 4.1.0 | **4.2.0** | peer 枚举追加 |
| React | 18 | **19** | 本插件只用 `createElement` + hooks，无需改 |

## 代码改动

```js
// lib/index.js · removeFromArchiveSet()
let current;
try { current = registry.archivedSessionIds; }
catch (e) { throw new Error("workspace registry is not started"); }
if (!Array.isArray(current) || !current.includes(sessionId)) return false;
// 0.2.3+：公开方法，走注册表串行写链
if (typeof registry.unarchiveSession === "function") {
  await registry.unarchiveSession(sessionId);
  return true;
}
// 旧运行时：直接写 domain state（保留）
```

## 可复用要点

1. **`private` 不是运行时不可见**：TS `private` 只影响编译期，运行时属性/方法仍在。
   但**私有 API 会绕过内部写链/校验**，有公开替代时应优先公开 API（本次 `unarchiveSession`）。
2. **客户端服务的方法也会消失**（`sessions.refresh`）——feature-detect 的兜底代码要保留，
   但不要把它当主路径；事件（`api-session/removed`）才是稳定契约。
3. 升级核查要**同时看 Host 和 Client**：Host 服务全在，不代表客户端也全在。
4. 门禁脚本的「真函数模式」需要 Electron 运行时 + `NODE_PATH` 指向 asar 的 node_modules。

## 相关文件

- 插件：`dsh-archived-sessions/lib/index.js`（`removeFromArchiveSet`）、`dsh-archived-sessions/package.json`
- 门禁：`scripts/check-peer-gate.mjs`（EXPECTED 扩到 26 项）
- 文档：`docs/plugin-compatibility.md`「DSH 0.3.0 兼容性专项」、根 `README.md`、插件 `README.md`
- 升级指南：`D:\DeepSeek Harness\resources\app.asar\dsh\node_modules\@deepseek-ai\dsh\docs\upgrade-guide\README.md`
