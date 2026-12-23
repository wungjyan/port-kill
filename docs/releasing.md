# 发布清单

Port Kill 通过 GitHub Actions 构建 Apple Silicon 与 Intel 两种 macOS 发行版。发布工作流由 `.github/workflows/release.yml` 定义，并在推送 `v*` 标签时触发。

发布由 `pnpm release <version>`（`scripts/release.mjs`）驱动：它会校验状态、把 `CHANGELOG.md` 的 `Unreleased` 段落定版、同步三处版本号，并创建提交和标签。推送是手动的一步，标签推送后才会触发线上构建。

## 1. 平时维护 CHANGELOG

发布文案不在发布时才写。每完成一个用户可见的改动，就把条目追加到 `CHANGELOG.md` 顶部的 `## Unreleased` 段落（按 `性能与稳定性 / 安全性 / 体验` 等分类）。发布时 `Unreleased` 里应当已经是本次要发布的完整内容。

## 2. 发布前验证

安装锁定依赖并执行与本次变更相关的检查：

```bash
pnpm install --frozen-lockfile
pnpm build
cargo test --manifest-path src-tauri/Cargo.toml
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
pnpm tauri build
```

桌面联调至少确认以下场景：

- 端口列表能正常加载，搜索与三种排序正常工作。
- 普通结束、强制结束、权限不足和列表过期提示符合预期。
- 同一进程监听多个端口时，影响范围提示完整。
- 端口被自动拉起时，回弹提示能够出现。
- 自动刷新失败时保留旧数据，手动刷新反馈正确。
- 深色、浅色主题及设置持久化正常。

## 3. 定版并发布

确认工作区干净（`Unreleased` 里的改动都已提交），然后先预览再发布。版本号遵循 SemVer，例如 `0.1.4`：

```bash
pnpm release 0.1.4 --dry-run   # 预览将要提取的 Release 说明，不改动任何文件
pnpm release 0.1.4             # 定版 CHANGELOG + 同步版本号 + 提交 + 打标签（本地）
```

`pnpm release 0.1.4` 会：

- 校验版本号合法、当前在 git 仓库内、工作区干净、`v0.1.4` 标签尚不存在、CHANGELOG 中没有该版本段落。
- 若 `## Unreleased` 为空（只有空行或小标题、没有实际条目），直接报错停下——避免推送标签后 CI 才发现没有 Release 说明。
- 把 `## Unreleased` 改写为 `## 0.1.4 - <当日日期>`，并在其上补一个新的空 `## Unreleased` 供下次使用。
- 通过 `scripts/bump-version.mjs` 把版本同时写入 `package.json`、`src-tauri/tauri.conf.json` 和 `src-tauri/Cargo.toml`。
- 创建 `chore(release): prepare v0.1.4` 提交，并打上带注释的 `v0.1.4` 标签。

确认无误后推送分支和标签以触发构建（脚本执行完会打印对应命令）：

```bash
git push origin <branch>
git push origin v0.1.4
```

也可以用 `pnpm release 0.1.4 --push` 在定版后直接推送。推送标签会立刻触发线上发布，请谨慎使用。

标签与三个项目版本不一致，或 CHANGELOG 中缺少对应版本标题时，构建会直接失败（这些在本地 `pnpm release` 阶段已被拦截）。标签推送后，在仓库的 Actions 页面确认两个架构任务都成功，再检查 GitHub Release 中的 `dmg` 与 `app.tar.gz` 产物。

## 4. 发布后检查

- 分别核对 Apple Silicon 与 Intel 产物名称和架构标识。
- 在干净环境安装并启动应用，确认端口扫描和进程操作可用。
- 检查 Release 正文是否来自正确的 CHANGELOG 版本段落。
- 若任一架构失败，先按下一节区分基础设施重试和代码/构建修复，不要直接递增版本号。

## 5. 构建任务失败处理

先查看失败任务是否真正执行了构建或产物上传。不同失败原因需要不同处理。

### 基础设施取消：重跑原工作流

以下情况不属于代码或构建缺陷，应保持原版本号、提交和标签不变，只重跑失败任务：

- runner 排队超时，或因 GitHub Actions 容量不足被取消，任务没有开始执行步骤。
- GitHub Actions、runner 或外部下载服务临时不可用。
- 构建过程因临时网络故障中断，代码、依赖锁定文件和工作流配置均未改变。

重跑失败任务：

```bash
gh run rerun <run-id> --failed
gh run watch <run-id> --exit-status
```

重跑成功后，确认两个架构和全部 Release 资产都已上传即可，不需要创建新的补丁版本。

如果失败任务已经创建了 Release，但缺少某个架构的产物，可以先把该 Release 临时标记为 Prerelease，避免用户把它当作完整正式版：

```bash
gh release edit <tag> --prerelease
```

补跑成功并确认资产完整后，再取消 Prerelease 标记：

```bash
gh release edit <tag> --prerelease=false
```

### 代码或构建修复：递增补丁版本

以下情况需要修复仓库内容，发布下一个补丁版本：

- 编译、测试、签名配置或打包步骤失败。
- 工作流、Tauri 配置或业务代码有误。
- 产物名称、架构或上传结果错误，需要修改代码后重新构建。

修复并提交后，按正常流程递增补丁版本发布，例如 `0.2.1` → `0.2.2`。不要修改、移动或重建已有版本标签来覆盖旧 Release，也不要删除旧标签后重新推送同一版本。

“不要复用同一标签覆盖发布”约束的是修改代码后覆盖已有版本；对未开始执行、因基础设施原因取消失败任务使用 GitHub Actions 的“重跑失败任务”不在此限。
