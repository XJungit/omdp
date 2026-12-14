# archive/ — 已归档插件与历史参考

本目录存放已停用/已被新版本替代的插件源码快照与历史版本备份，**留作历史参考**，不再维护。

按时间线（旧 → 新）：

## dsh-vision-bridge-0.1.12-2026-10-18T18-06-04/
`@omdp/dsh-vision-bridge` v0.1.12 源码快照（最后一个发布版本，npm 上仍可安装）。
**2026-10-18 主动停用**：使用方不再需要该桥接，故移出活跃插件列表
（不再随 tag 发布、不再出现在 `README.md` 的插件矩阵）。
保留原因：其中的「多模态/文本模型自动分流」与「文本模型代看端点」实现仍有参考价值。

## dsh-key-fallback-3.3.4-2026-11-16T13-45-30/
`@omdp/dsh-key-fallback` v3.3.4 源码快照（最后一个发布版本，npm 上仍可安装）。
**2026-11-16 主动停用**：**需求消失——不再需要多 key 轮换**，故移出活跃插件列表
（不再随 tag 发布、不再出现在 `README.md` 的插件矩阵、已从
`scripts/check-peer-gate.mjs` 的活跃矩阵移出）。
⚠️ 不是被 DSH 原生能力取代——DSH 至今没有等价的多 key 池/轮换能力。
保留原因：其中的「包装 `ctx.credentials.resolve` 切换 key」接缝设计、
「双配置后端自动判别（`settings.yaml` ↔ profile entry config）」与
「`0.1.7` 迁移后遗留池一次性救援」实现仍有参考价值（详见
`docs/plugin-compatibility.md` §4）。
同期消费端清理：`~/.dsh/profiles/desktop` 已卸载该包（`dependencies` /
`dsh.profile.bundles` / `cordis.patch.yml` 条目三处齐删），并删除了凭证文件里的
`key_fallback_agnes_key1` / `key_fallback_sensenova_key1` 两条 ref 与
`~/.dsh/.key-fallback-migrated` 标记文件。
⚠️ **备份中的历史副本按决策保留不动**：`~/.dsh/backups/credentials_*`（DSH 自动
凭证快照）与本次手动回滚备份 `.credentials.yaml.bak-kfarchive-*` 里仍含这两把 key 的
明文——它们不是「当前生效的凭据」，删 `refs` 后 DSH 不会再解析它们。

## dsh-connector-0.3.11-2026-12-12T21-32-49/
`@omdp/dsh-connector` v0.3.11 源码快照（最后一个发布版本，npm 上仍可安装）。
**2026-12-12 主动停用**：作者决定停用并归档，后续维护集中在 `@omdp/dsh-archived-sessions`
（不再随 tag 发布、不再出现在 `README.md` 的插件矩阵、已从
`scripts/check-peer-gate.mjs` 的活跃矩阵移出）。
保留原因：其中的「顶层零第三方 static import + `jsdom` 懒加载兜底」、「CRLF 容错解析」、
「volatile `Config` / `settings.replace()` 与 `settings.yaml` 双配置后端」实现仍有参考价值
（详见 `docs/plugin-compatibility.md` §2）。
同期仓库/消费端清理：源码 `git mv` 至本目录（6 个文件 100% rename）；根 `package.json`
裸镜像改为指向 `@omdp/dsh-archived-sessions`；`~/.dsh/profiles/desktop` 已卸载该包。
（目录内另含开发期 `package-lock.json`，属未跟踪产物。）

## dsh-gitbash-win/
Windows GitBash 兼容插件（开源参考实现，来自 `buhuikongpan/dsh-win-gitbash`）；
作为「DSH 插件真实实现」的研读样例保留。

## resume-stream/
`@omdp/dsh-resume-stream` 的 v1.0.14 源码快照（原独立仓库 `XJungit/resume-stream` 的最终状态）。
**2026-12-14 归档**：原独立 GitHub 仓库已删除，内容（含 `.github/workflows/publish.yml`、
`repo-history.bundle` 全 62 个提交历史、本地开发期 `test/`）并入本目录；npm 上 1.0.0–1.0.14
仍可安装。详见 `resume-stream/REPO-ARCHIVE.md`。

## key-fallback-v1.0.7-2026-08-26T04-18-34/
`@omdp/dsh-key-fallback` v1.0.7 发布版本源码快照（**开发期快照**，与上方的
退场归档快照 `dsh-key-fallback-3.3.4-…/` 性质不同：这些是当年发版前的临时备份，
不带停用含义）。

## key-fallback-v1-installed-backup-2026-08-26T05-46-58/
v1 安装在 profile 时的备份（cordis 配置 + lib）。

## key-fallback-installed-v1-backup-2026-08-26T06-52-58/
v1 安装在 profile 时的备份（含 README，另一个时间点）。

## key-fallback-installed-v3-wrap-2026-08-26T09-18-34/
v3「wrap」方案安装在 profile 时的备份。

## key-fallback-v3-design-draft-2026-08-26T09-53-08/
v3 设计草案（`lib_client.js`/`lib_index.js` 为命名草稿版）。

---

> 维护约定：新插件版本发布前的源码快照按「插件名-版本-时间戳」命名放入本目录；
> DSH 源码/文档抄本、测试用 settings 快照等一次性产物**不要**放这里。
