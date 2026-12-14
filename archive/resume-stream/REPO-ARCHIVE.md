# resume-stream — 原独立 GitHub 仓库归档记录

- **原仓库**：https://github.com/XJungit/resume-stream
- **归档日期**：2026-12-14
- **仓库状态**：已删除（GitHub 端，删除原因：内容已完整并入本仓库，避免双份维护）
- **默认分支**：`main`
- **仓库 HEAD**：`48a287940e46b583069ab217b569c5924d1c67f9`（`v1.0.14: same-step AgentLoop retry, compact UI, bounded fallback`，2026-08-24）
- **标签**：`v1.0.0` → `ab8c9758eeb875976d5c545572512eeaf5a89149`（GitHub Release `v1.0.0`，2026-08-23）
- **提交数**：62（完整历史见 `repo-history.bundle`）
- **npm**：`@omdp/dsh-resume-stream` 1.0.0 – 1.0.14 均已发布（`latest = 1.0.14`，仍可安装）

## 归档内容

| 路径 | 说明 |
|---|---|
| `README.md` | 仓库 HEAD 的 README，仅额外加了一行归档横幅 |
| `package.json` / `cordis.patch.yml` | 与仓库 HEAD 逐字节一致 |
| `lib/index.js` / `lib/client.js` | 与仓库 HEAD 逐字节一致 |
| `.github/workflows/publish.yml` | 原仓库的 npm 发布 workflow（release 触发） |
| `test/mock-cut-server.mjs` / `test/resume-stream.test.mjs` | 本地开发期测试（未提交进原仓库） |
| `repo-history.bundle` | `git bundle --all`，含 `main` 全部 62 个提交与 `v1.0.0` 标签 |

## 恢复方式

```sh
git clone repo-history.bundle resume-stream
```

## 说明

- 该插件自 2026-08-24 的 v1.0.14 后不再更新；本目录仅作历史参考，不参与发布。
- 仓库中的 `test/` 目录从未提交到 GitHub，但保留在本地归档中（README 的「验证」章节引用它）。
