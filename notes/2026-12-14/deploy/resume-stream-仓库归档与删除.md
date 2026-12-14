# resume-stream：原独立仓库归档进 omdp（2026-12-14）

**分类**：deploy

## 背景

`@omdp/dsh-resume-stream` 早前已停更，但它的**独立 GitHub 仓库**
`https://github.com/XJungit/resume-stream` 一直保留。用户要求「删除这个仓库，内容归档到 omdp」。

## 结论

- omdp 的 `archive/resume-stream/` 其实**已经是仓库 HEAD（v1.0.14）的快照**：
  `package.json` / `cordis.patch.yml` / `lib/index.js` / `lib/client.js` 与远端逐字节一致，
  仅 `README.md` 多了一行归档横幅、并多出未提交的本地 `test/`。
- 本次补齐了仓库独有、归档里缺的内容：
  - `.github/workflows/publish.yml`（原仓库的 npm 发布 workflow）；
  - `repo-history.bundle`（`git bundle --all`，含 `main` 全部 62 个提交 + `v1.0.0` tag，约 54 KB）；
  - `REPO-ARCHIVE.md`（原仓库 URL、HEAD SHA、tag/release、提交数、npm 版本清单、恢复命令）。
- `archive/README.md`、根 `README.md` 目录树、`AGENTS.md` 已同步说明「2026-12-14 删除独立仓库并归档」。

## 关键坑：GitHub 删除仓库的权限

`DELETE /repos/{owner}/{repo}` **需要 classic token 的 `delete_repo` scope**（或 fine-grained
token 的 Administration 写权限）。**仓库自身的 `permissions.admin = true` 并不够**：
本机 `GITHUB_TOKEN` / `gh` keyring token 的 scopes 都是 `gist, read:org, repo, workflow`，
不含 `delete_repo`，所以 API/`gh repo delete` 会被 403 拒绝。
此时只能：① 在 GitHub 网页 Settings → Danger Zone 手动删除；或 ② 换一个有 `delete_repo`
scope 的 token 再调 API。

## 可复用要点

1. 归档前先用 `git clone` 拉最新 HEAD，对共同文件做 SHA256 对比，确认本地快照是否已覆盖；
   不要假设「archive 目录里有一份」就是最新。
2. `git bundle create <file> --all` 可以把完整历史（含 tag）塞进一个文件，
   `git bundle verify` 校验，恢复用 `git clone <file>`；适合仓库即将删除时保留历史。
3. 仓库级 `permissions.admin` 只说明账号对仓库有管理权，不代表 token 具备 `delete_repo` 操作 scope。

## 相关文件

- `archive/resume-stream/REPO-ARCHIVE.md`
- `archive/resume-stream/repo-history.bundle`
- `archive/README.md` / 根 `README.md` / `AGENTS.md`
