---
name: pull-and-package-macos
description: 拉取 orca-hu 最新远程代码并重新编译打包为“my agent”的 macOS 安装包（DMG、ZIP）。支持选择架构：默认 arm64（Apple Silicon），可选 x64（Intel/amd64）或 both（双架构）。当用户说“更新远程代码”“重新拉取代码并打包”“重新编译成安装包”“用 my agent 重新打包”等时使用。
---

# 拉取最新代码并打包 my agent（macOS arm64 / x64）

适用仓库：`/Users/jemmy/we-work/orca-hu`（fork 自 stablyai/orca），分支 `main` 跟踪 `origin/main`。
产物与进程名已改为 `my agent`（Linux 可执行/包名等不支持空格处用 `my-agent`）；`appId`（`com.stablyai.orca`）、协议 `orca://`、CLI 命令名 `orca` / `orca-ide` / `orca.exe` 是刻意保留的，不要改。
重命名改动**未提交**，长期保留在工作区（约 25 个文件）。不要在用户未要求时 commit/push。

## 架构模式（默认 arm64）

先判断用户要求的架构，未明确指定时一律用默认 `arm64`：

| 模式            | 何时选择                                        | electron-builder 参数                                                     | app 目录（`<APP_DIR>`）       | 主要产物                                                                 |
| --------------- | ----------------------------------------------- | ------------------------------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------ |
| `arm64`（默认） | 未提及架构，或说 Apple Silicon / M 系列 / arm64 | `--mac dmg zip --arm64`                                                   | `dist/mac-arm64/my agent.app` | `dist/my-agent-macos-arm64.dmg`、`dist/my agent-<version>-arm64-mac.zip` |
| `x64`（Intel）  | 说 Intel / x64 / amd64 / x86_64                 | `--mac dmg zip --x64`                                                     | `dist/mac/my agent.app`       | `dist/my-agent-macos-x64.dmg`、`dist/my agent-<version>-mac.zip`         |
| `both`          | 说双架构 / 两个架构 / both                      | `--mac`（不带 `--arm64`/`--x64`，由 config 的 x64+arm64 target 各出一份） | 上述两个目录各一份            | 上述两类产物都有                                                         |

- 下文命令中的 `<ARCH>` 必须替换成**字面量** `arm64` 或 `x64`（终端禁用 shell 变量替换，不能写 `$ARCH`）。
- 在 Apple Silicon（arm64）主机上打 `x64` 或 `both` 前，先执行 `pnpm install:release` 安装 x64 原生变体（`@parcel/watcher-darwin-x64`、`@koffi/koffi-darwin-x64` 等），否则 `assertPackagedNativeVariantsInstalled` 会失败。在 Intel（x64）主机上打 x64 无需此步。
- 交叉编译 x64 的 Rust 组件（`native/orca-terminal-host`）时，`buildRustBinary` 会自动 `rustup target add x86_64-apple-darwin`。
- Swift 辅助工具默认构建 universal（arm64+x86_64），打包时 `thin-macos-fat-binaries` 按目标架构裁剪。
- 在 arm64 Mac 上验证 x64 产物：用 `file` 确认架构为 `x86_64`；直接启动 x64 app 需要 Rosetta 2（未安装时不要强行启动冒烟，可提示用户或跳过）。
- `both` 模式下一次 `electron-builder --mac` 会依次产出 x64 和 arm64 两套 dmg/zip。

## 流程总览

1. 检查工作区与 stash
2. fetch 远程并 `--ff-only` 快进
3. 恢复重命名改动，解决冲突
4. 锁文件变化时重装依赖
5. 检查并确保远程服务端模板 `out/orcad-template` 存在且与当前源码兼容
6. 构建桌面资产 + 原生组件 + Electron 运行时
7. `electron-builder` 按架构模式打 `dmg zip`（默认 arm64，可选 x64 / both），验证产物和进程名

长命令统一放宽超时：fetch 900000ms、桌面构建 1200000ms、打包 1800000ms、check:changed 900000ms。

## 1. 检查工作区

```sh
git --no-optional-locks status -sb
git --no-pager log --oneline -n 1
git --no-pager stash list
grep -n "productName:" config/electron-builder.config.cjs
```

- 工作区有改动 → 用 stash 保存后再拉取：
  ```sh
  GIT_EDITOR=true git stash push -m "my agent rename (round N)"
  ```
- 工作区干净且 `productName` 是 `'Orca'` → 重命名改动不在工作区。检查 `stash list` 是否有 `my agent rename`（上一轮可能残留 stash）；有则直接进入第 2 步、第 3 步 pop 它；没有则停下来问用户，不要凭空重做重命名。

## 2. 拉取并快进

```sh
GIT_TERMINAL_PROMPT=0 git fetch --all --prune
git --no-pager rev-list --left-right --count HEAD...origin/main
git merge --ff-only origin/main
```

仓库很大（几十到几百 MB），fetch 超时是正常的，重试即可（已下载对象会复用）。不要用 rebase/merge 产生新提交，必须 ff-only。

## 3. 恢复改动并解决冲突

```sh
git stash pop
```

有冲突时列出并查看：

```sh
git --no-optional-locks diff --name-only --diff-filter=U
grep -n -B 3 -A 25 '^<<<<<<<' <冲突文件...>
```

解决原则：**保留上游新增逻辑，只在冲突区域套用 my agent 新名称**，改完 `git add <文件>`，再 `git stash drop`（若 stash 仍在列表中）。

已知易冲突文件及正确合并方式：

- `config/electron-builder.config.cjs`
  - `productName: 'my agent'`、`protocols: [{ name: 'my agent', schemes: ['orca'] }]`
  - 保留上游新字段（如 `releaseInfo: createUpdateManifestReleaseInfo()`、`disableAsarIntegrity`、`dmg.format: 'ULFO'`、Linux `syncDesktopName: true`、`GenericName`/`Keywords`、Windows `artifactName: getWindowsInstallerArtifactName()`）
  - `win.executableName: 'my agent'`
  - `dmg.artifactName: 'my-agent-macos-${arch}.${ext}'`
  - `linux.executableName: 'my-agent'`；上游若已移除 `mimeTypes` / `StartupWMClass` 则不要加回
  - `appImage.artifactName`: `my-agent-linux-arm64.${ext}` / `my-agent-linux.${ext}`
  - `deb`: `packageName: 'my-agent'`, `artifactName: 'my-agent_${version}_${arch}.${ext}'`
  - `rpm`: `packageName: 'my-agent'`, `artifactName: 'my-agent-${version}.${arch}.${ext}'`
  - 注释里的旧名可顺手改成 my agent，但别删上游注释/逻辑
- `config/windows-package-architecture.cjs`：`getWindowsInstallerArtifactName` 返回 `my-agent-windows-setup-arm64.${ext}` / `my-agent-windows-setup.${ext}`；保留上游注释。同步测试 `config/scripts/windows-package-architecture.test.mjs`。
- `resources/darwin/bin/orca`：保留上游新增逻辑（如 `read_packaged_version`、`ORCA_DISABLE_BUN_AOT_RUNTIME` 的 AOT 块）；设置：
  - `ELECTRON="$CONTENTS/MacOS/my agent"`
  - `NODE_CONTENTS="$CONTENTS/Helpers/my agent.app/Contents"`、`NODE="$NODE_CONTENTS/MacOS/my agent"`
  - AOT 候选目录含 `"$HOME/Library/Application Support/my agent"`（可同时保留旧的 `Orca`/`orca` 兜底）
- `src/main/daemon/daemon-entry.ts`：`process.execPath.endsWith('/my agent.app/Contents/MacOS/my agent')`
- `src/main/daemon/executable-host/macos/macos-daemon-bundle.ts`：`MAC_TERMINAL_HOST_BUNDLE = 'my agent.app'`、`MAC_TERMINAL_HOST_EXECUTABLE = 'my agent'`
- `config/scripts/macos/terminal-host-bundle/macos-terminal-host-bundle.cjs`：`MAC_TERMINAL_HOST_NAME = 'my agent'`、`MAC_TERMINAL_HOST_EXECUTABLE = 'my agent'`
- `config/scripts/desktop-distribution/macos/adhoc-mac-manifests.mjs`：期望 `my agent-${version}[-arm64]-mac.zip` 和 `my-agent-macos-${arch}.dmg`；同步 `adhoc-mac-manifests.test.mjs`
- `config/scripts/desktop-distribution/appimage/static-appimage-package-contract.cjs`：`my-agent-linux.AppImage` / `my-agent-linux-arm64.AppImage`
- `src/main/daemon/executable-host/macos/macos-daemon-bundle-retirement.ts`：跟随上游；上游若简化为只排除 `MAC_TERMINAL_HOST_BUNDLE` 就保持。

重命名全量清单（用于核对防遗漏）：

| 文件                                                                                                                         | 关键内容                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `config/electron-builder.config.cjs`                                                                                         | productName、win/linux executableName、dmg/appImage/deb/rpm/nsis artifactName |
| `config/scripts/desktop-distribution/appimage/static-appimage-package-contract.cjs`                                          | AppImage 期望文件名                                                           |
| `config/scripts/desktop-distribution/macos/adhoc-mac-manifests.mjs` (+ `.test.mjs`)                                          | mac zip/dmg manifest 名                                                       |
| `config/scripts/development/electron-bundle-cache/dev-electron-bundle-identity.mjs`                                          | `DEV_BUNDLE_DISPLAY_NAME = 'my agent Dev'`                                    |
| `config/scripts/development/launch/run-electron-vite-dev.mjs`                                                                | dock title 默认 `my agent: ...`                                               |
| `config/scripts/macos/terminal-host-bundle/macos-terminal-host-bundle.cjs`                                                   | Helper 名/可执行名                                                            |
| `config/scripts/windows-package-architecture.cjs` (+ `.test.mjs`)                                                            | Windows 安装包名                                                              |
| `config/scripts/desktop-distribution/runtime-verification/smoke-packaged-cli.mjs`、`smoke-packaged-hang-watchdog-worker.mjs` | 默认 app 路径 `dist/mac-arm64/my agent.app`                                   |
| `config/scripts/diagnostics/macos-launch/macos-launch-diagnostics.sh`                                                        | dmg 名、`my agent.app`                                                        |
| `resources/darwin/bin/orca`                                                                                                  | `MacOS/my agent`、`Helpers/my agent.app`、`Application Support/my agent`      |
| `resources/linux/bin/orca-ide`                                                                                               | 候选可执行名首位 `my-agent`                                                   |
| `resources/linux/packaging/after-install.sh`、`after-remove.sh`                                                              | `/opt/my agent`、`/opt/my-agent`                                              |
| `src/main/startup/profile-startup/dev-instance-identity.ts`                                                                  | `BASE_APP_NAME = 'my agent'`                                                  |
| `src/main/daemon/daemon-process-name.ts`                                                                                     | `/proc/self/comm` 写入 `my agent`                                             |
| `src/main/daemon/daemon-entry.ts`                                                                                            | providerSpawn 的 `endsWith('/my agent.app/Contents/MacOS/my agent')`          |
| `src/main/daemon/executable-host/macos/macos-daemon-bundle.ts`                                                               | Helper bundle/exec 常量                                                       |
| `src/main/cli/appimage/appimage-copy-pre-extraction.ts`、`appimage-generation-stable-launcher.ts`                            | `my-agent`                                                                    |
| `src/main/cli/installation/cli-command-inspection.ts`                                                                        | `PACKAGED_LINUX_LAUNCHER_DIRECTORIES` 含 `/opt/my agent`、`/opt/my-agent`     |
| `native/windows-cli-launcher/src/main.rs`、`build.rs`                                                                        | `my agent.exe`、ProductName/FileDescription                                   |
| `native/windows-cli-launcher` 无关的 `resources/bin/orca.exe`                                                                | CLI 名，保持不变                                                              |

检查新提交是否引入新的旧名硬编码（通常只在注释/测试里）：

```sh
git --no-pager diff <old-head> <new-head> -- config src native resources | grep -nE '^\+.*(Orca Agents|Orca\.exe|orca-agents|orca-macos-|orca-windows-setup|orca-linux|Orca\.app/Contents/MacOS/Orca)'
```

若出现新的打包/校验脚本默认路径（如 `dist/mac-arm64/Orca.app`），一并改成 `my agent.app`。

注意：`smoke-packaged-cli.mjs`、`smoke-packaged-hang-watchdog-worker.mjs` 的默认路径目前只写了 `dist/mac-arm64/my agent.app`；打 x64 时通过 `--app-dir=dist/mac/my agent.app` 传入，或顺手按架构补默认值。

清理生成的未跟踪目录 `.anti-slop-plugin/`（否则 `check:changed` 会 lint 它并失败）：

```sh
rm -rf .anti-slop-plugin
```

## 4. 重装依赖（锁文件变化时）

```sh
pnpm install --frozen-lockfile
pnpm -C mobile install --frozen-lockfile
```

只要拉取期间 `pnpm-lock.yaml` / `package.json` / `mobile/pnpm-lock.yaml` 有变化就执行（很快会 no-op）。`build:mobile-web` 依赖 `mobile/node_modules`。

## 5. 检查远程服务端模板（orcad-template）

`out/orcad-template` 是桌面端通过 SSH 部署到远程 Linux 主机的服务端产物；缺失时 `electron-builder` 只会打印 `[packaged-orcad-template] skipped: this build ships no orcad template`，安装包能打出来但 SSH Worktree 会报 `artifactsUnavailable`。打包前必须检查：

```sh
ls -ld out/orcad-template
node -e 'const {verifyPackagedOrcadTemplate}=require("./config/scripts/orcad-distribution/template/verify-packaged-orcad-template.cjs"); verifyPackagedOrcadTemplate("out"); console.log("template verify OK");'
```

兼容性检查（当前源码 vs 模板）：

```sh
node -e '
const fs=require("fs");
const {orcadTemplateCommonFilenames,orcadMobileWebAssetFilenames}=require("./src/shared/remote-runtime/orcad-distribution/orcad-artifacts.ts");
const m=JSON.parse(fs.readFileSync("out/orcad-template/orcad-template.json","utf8"));
const mobile=orcadMobileWebAssetFilenames(fs.readFileSync("out/orcad-template/out/mobile-web/manifest.json","utf8"));
const expected=orcadTemplateCommonFilenames(mobile);
const actual=Object.keys(m.commonSha256);
console.log("missing:", expected.filter(f=>!actual.includes(f)));
console.log("extra:", actual.filter(f=>!expected.includes(f)));
console.log("missing files:", expected.filter(f=>!fs.existsSync("out/orcad-template/"+f)));
'
```

- `missing` / `extra` / `missing files` 都应输出空数组 `[]`。若当前提交修改了 `ORCAD_ARTIFACTS`（`src/shared/remote-runtime/orcad-distribution/orcad-artifacts.ts`），模板 `commonSha256` 会与其不一致。
- 还要核对 `src/shared/node-runtime/node-runtime-pin.ts` 的 `version` / 各 target `executableSha256` 与 `out/orcad-template/targets/<target>/.runtime-node` 内容一致（客户端 `verifyTemplateMarkers` 会校验 pinned Node 哈希）；以及 `src/shared/remote-runtime/orcad-distribution/local-build-compatibility-contract.ts` 的 `daemonProtocolVersion` 是否变了（当前 75，客户端/服务端必须协议一致）。

当前模板来自官方 `v1.4.314`（pin Node `24.22.3`、协议 `75`），并已刷新为当前源码的公共 JS 入口。若检查失败：

1. **只是缺少/更新了公共 JS 入口**（常见：上游在 `ORCAD_ARTIFACTS` 新增 `*.js` worker/fork 入口，例如 `wsl-transcript-fs-process-entry.js`）：
   - 用当前源码重新生成公共 JS 入口：写临时脚本 `import` `config/scripts/orcad-distribution/server-bundle/orcad-node-javascript.mjs` 并调用 `buildOrcadNodeJavaScript('/tmp/orcad-js-current')`；
   - 把输出文件复制进 `out/orcad-template/`（跳过不在 `expected` 清单里的文件，例如 `daemon-relay-entry.js`），逐个更新 `manifest.commonSha256[filename]` 为文件 sha256；删除 `manifest.commonSha256` 里不在 `expected` 的 key（`verifyPackagedOrcadTemplate` 会拒绝多余 key）；用 `verifyPackagedOrcadTemplate("out")` 复验。
2. **模板完全缺失，或 `node-runtime-pin.ts` / `daemonProtocolVersion` 已升级导致模板过期**：
   - 本机 arm64 Mac 没有 Docker/Linux 工具链，无法本地交叉构建 Linux 目标（`node-pty`、`orca-provider-exec`、`orca-terminal-host` 等需在 Linux 编译），不要尝试 `pnpm run build:orcad-template`；
   - 从与当前源码 pin/协议匹配的官方 GitHub release（`https://github.com/stablyai/orca/releases`）下载 `orca-macos-arm64.dmg`（先用 `node-runtime-pin.ts` 和 `local-build-compatibility-contract.ts` 的 pin/协议检查 release 是否匹配，如 v1.4.314 对应 Node 24.22.3 / 协议 75）：
     - 挂载 DMG，复制 `Orca.app/Contents/Resources/orcad-template` 到 `out/orcad-template`；
     - 官方模板是「压缩后」的（`schemaVersion: 5`，`packagedCommonPaths` 指向 app 资源，部分 target 的 `packagedRipgrep` / `packagedBrowser` 引用 app 的 Resources），需要反压缩成自包含模板：
       - 对 `commonSha256` 中模板目录缺失的文件，按 `packagedCommonPaths[filename]` 映射从官方 App 的 `Contents/Resources/<mapped>` 复制回模板目录（`app.asar.unpacked/...` 与 `node_modules/...` 都相对 `Contents/Resources`）；
       - 对 `packagedRipgrep: true` 的 target，从 `Contents/Resources/ripgrep/<platform>-<arch>/rg[.exe]` 复制到 `out/orcad-template/targets/<target>/ripgrep/<platform>-<arch>/rg[.exe]` 并删除该 target 的 `packagedRipgrep` 字段；
       - 对 `packagedBrowser: true` 的 target，从 `Contents/Resources/<browserName>` 复制到 `out/orcad-template/targets/<target>/<browserName>`，保留 `browserName`/`browserSha256`，删除 `packagedBrowser` 字段；
       - 删除 manifest 的 `packagedCommonPaths`；
     - 卸载 DMG；
     - 再按上面 (1) 刷新公共 JS 入口并更新 `commonSha256`（确保新增/变化的 JS 入口与当前源码一致）；
     - `verifyPackagedOrcadTemplate("out")` 必须通过。
   - 如果无法取得兼容模板，停下来告诉用户，不要静默打出缺模板的包。

## 6. 构建与打包

原生组件 `native/orca-terminal-host` 需要 Rust/cargo。先确认：

```sh
/Users/jemmy/.cargo/bin/cargo --version
```

若缺失，安装 rustup（用户级）：

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs -o /tmp/rustup-init.sh && sh /tmp/rustup-init.sh -y --no-modify-path --profile minimal --default-toolchain stable
```

终端工具**禁止 shell 变量替换**（`$VAR`、`$(...)` 等），不能写 `PATH="$HOME/.cargo/bin:$PATH"`。直接用字面量完整 PATH（node 版本目录如变化，先 `which pnpm` 再调整）：

```
PATH=/Users/jemmy/.cargo/bin:/Users/jemmy/.dbx/bin:/opt/homebrew/bin:/opt/homebrew/sbin:/Users/jemmy/.bun/bin:/Users/jemmy/Library/Python/3.13/bin:/Users/jemmy/.nvm/versions/node/v24.14.1/bin:/Users/jemmy/.codebuddy/bin:/Users/jemmy/bin:/Users/jemmy/.local/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/go/bin:/Users/jemmy/go/bin
```

执行顺序（`<PATH_LITERAL>` 为上面的字面量 PATH；先定好架构模式，`<ARCH>` 写成字面量 `arm64` 或 `x64`）：

```sh
rm -rf dist
pnpm run build:desktop:assets
PATH=<PATH_LITERAL> pnpm run build:native
PATH=<PATH_LITERAL> pnpm run ensure:electron-runtime
```

然后按模式选一条 `electron-builder` 命令：

```sh
# arm64（默认）
ORCA_REQUIRE_ORCAD_TEMPLATE=1 PATH=<PATH_LITERAL> pnpm exec electron-builder --config config/electron-builder.config.cjs --mac dmg zip --arm64
# x64（Intel）
ORCA_REQUIRE_ORCAD_TEMPLATE=1 PATH=<PATH_LITERAL> pnpm exec electron-builder --config config/electron-builder.config.cjs --mac dmg zip --x64
# both（双架构）
ORCA_REQUIRE_ORCAD_TEMPLATE=1 PATH=<PATH_LITERAL> pnpm exec electron-builder --config config/electron-builder.config.cjs --mac
```

要点：

- `ORCA_REQUIRE_ORCAD_TEMPLATE=1` 必须带上：缺模板时直接失败，而不是 `[packaged-orcad-template] skipped` 静默打出无远程服务端的包。
- 只打单一架构时必须显式写 `--mac dmg zip --arm64` 或 `--mac dmg zip --x64`。只写 `--mac --arm64`（或 `--mac --x64`）仍会因 config 的 `mac.target` 同时含 x64/arm64 试图打另一架构，并因缺少另一架构原生依赖失败。
- `both` 模式反过来：用 `--mac` 且**不要**传 `--arm64`/`--x64`，让 config 的两套 target 都产出；前提是已 `pnpm install:release`。
- x64 / both 在 arm64 主机上开始打包前执行 `pnpm install:release`（安装 x64 原生变体）。
- `build:desktop:assets` 若只在末尾 mobile 校验失败（如 iOS `URL.canParse`，或 `[verify-mobile-web-app-bundle] ... is stale: ... a fresh build produces ...`），单独重跑 `pnpm run build:mobile-web`；若已打印 `[verify-packaged-mobile-web-bundle] OK` 且 `out/mobile-web` 存在可继续打包；若失败发生在更早步骤则需排查。
- 本地无 Developer ID 证书，日志出现 `skipped macOS application code signing ... ad-hoc` 属正常。
- 打包日志应包含：`[verify-packaged-orcad-template] OK — verified 9 Node targets`、`[compact-packaged-orcad-template] OK — deduplicated ...`、`[verify-packaged-daemon-entry] OK — <ARCH> terminal host served a PTY`、`[macos-terminal-host] OK — .../Helpers/my agent.app`、`[verify-packaged-rust-terminal-host] OK`、`[thin-macos-fat-binaries] OK — thinned ... to <ARCH>`。

## 7. 验证

产物检查（版本号用 `package.json` 的 version，当前 1.4.214；`<APP_DIR>`：arm64 用 `dist/mac-arm64/my agent.app`，x64 用 `dist/mac/my agent.app`，`both` 两个都查）：

```sh
ls -lh dist/
plutil -p "<APP_DIR>/Contents/Info.plist" | grep -E "CFBundle(Name|DisplayName|Executable|ShortVersionString|Identifier)"
plutil -p "<APP_DIR>/Contents/Helpers/my agent.app/Contents/Info.plist" | grep -E "CFBundle(Name|DisplayName|Executable|Identifier)"
file "<APP_DIR>/Contents/MacOS/my agent"
```

期望产物：

- arm64：`dist/my-agent-macos-arm64.dmg`、`dist/my agent-<version>-arm64-mac.zip`、`dist/latest-mac.yml`、`dist/mac-arm64/my agent.app`
- x64：`dist/my-agent-macos-x64.dmg`、`dist/my agent-<version>-mac.zip`、`dist/latest-mac.yml`、`dist/mac/my agent.app`
- both：以上两者都有

主应用与 Helper 的 CFBundleName/CFBundleDisplayName/CFBundleExecutable 均为 `my agent`，Identifier 为 `com.stablyai.orca`；`file` 应对应 `arm64` 或 `x86_64`。

打包后的远程服务端模板检查（缺模板会导致 SSH Worktree 报 `artifactsUnavailable`）：

```sh
node -e 'const {verifyPackagedOrcadTemplate}=require("./config/scripts/orcad-distribution/template/verify-packaged-orcad-template.cjs"); verifyPackagedOrcadTemplate("<APP_DIR>/Contents/Resources"); console.log("packaged template OK");'
ls "<APP_DIR>/Contents/Resources/orcad-template/targets/linux-x64-glibc/bin"
```

应输出 `[verify-packaged-orcad-template] OK — verified 9 Node targets`，且 `targets/linux-x64-glibc/bin` 下有 `orca-terminal-host`、`orca-provider-exec`，`node_modules/node-pty/build/Release/pty.node` 存在。

进程名冒烟测试（后台启动、临时 userData、不抢焦点；终端禁用 `$()`，用 `node -e` 内联脚本；arm64 直接可用，x64 在 arm64 主机上需要 Rosetta 2，未安装则跳过并改看 `file` 输出）：

```sh
node -e 'const { spawn, execFileSync } = require("node:child_process"); const fs = require("node:fs"); const ud = "/tmp/my-agent-smoke-ud"; fs.rmSync(ud, { recursive: true, force: true }); const app = "dist/mac-arm64/my agent.app"; const child = spawn(app + "/Contents/MacOS/my agent", ["--user-data-dir=" + ud], { env: { ...process.env, ORCA_BACKGROUND_LAUNCH: "1" }, stdio: "ignore" }); setTimeout(() => { const out = execFileSync("ps", ["-Ao", "pid,comm"], { encoding: "utf8" }); console.log(out.split("\n").filter((l) => l.includes(app)).join("\n")); child.kill("SIGTERM"); setTimeout(() => { try { execFileSync("pkill", ["-f", "my-agent-smoke-ud"]); } catch {} fs.rmSync(ud, { recursive: true, force: true }); process.exit(0); }, 2000); }, 6000);'
```

x64 或 both 验证时把脚本里的 `const app = "dist/mac-arm64/my agent.app"` 换成 `const app = "dist/mac/my agent.app"` 并对每个架构分别跑一遍。

期望看到：`<APP_DIR>/Contents/MacOS/my agent`、`my agent Helper.app/Contents/MacOS/my agent Helper`、`my agent Helper (Renderer).app/.../my agent Helper (Renderer)`。

代码检查：

```sh
pnpm check:changed --base=HEAD
```

必须全部通过（29 项左右）。若因 `.anti-slop-plugin/` 报错，删除该目录后重跑。

## 可选：安装到 /Applications

仅在用户明确要求时执行。

```sh
ps -Ao pid,comm | grep "/Applications/my agent.app"
```

若有运行中的旧版本，先让用户退出或终止它（替换运行中的 app 会失败/污染状态）。`<ARCH>` 用目标架构的字面量（`arm64` 或 `x64`；`both` 时选择与当前机器匹配的 DMG，或让用户指定）：

```sh
rm -rf "/Applications/my agent.app"
hdiutil attach -nobrowse -readonly dist/my-agent-macos-<ARCH>.dmg
ls /Volumes/ | grep "my agent"
ditto "/Volumes/my agent <version>-<volume-suffix>/my agent.app" "/Applications/my agent.app"
hdiutil detach "/Volumes/my agent <version>-<volume-suffix>"
```

（卷名以 `ls /Volumes/` 实际输出为准，例如 `my agent 1.4.214-arm64`；x64 通常不带架构后缀。挂在 `/Applications` 的 app 是通用单 app 包，架构以安装的 DMG 为准。）

验证 plist 后可用同样的 `node -e` 方式从 `/Applications/my agent.app/Contents/MacOS/my agent` 冒烟启动确认。

注意：

- ad-hoc 签名下 `codesign --verify --deep --strict` 会报 `code has no resources but signature indicates they must be present`（退出码 1），对 `dist/` 源产物同样如此，不代表损坏；以实际启动为准。
- Gatekeeper 拦截时：`xattr -dr com.apple.quarantine "/Applications/my agent.app"`，或右键→打开。

## 其他约定

- 不要用 `git pull` 直接拉（脏工作区会拒绝）；始终 stash → fetch → `merge --ff-only` → stash pop。
- 不要运行裸 `tsc`，用 `pnpm check:changed` 或 `pnpm tc:*`。
- 不要窃取桌面焦点：启动应用用 `ORCA_BACKGROUND_LAUNCH=1` + 临时 `--user-data-dir`，验证完立即 SIGTERM 并清理临时目录与进程。
- 架构默认 `arm64`；用户明确说 Intel/amd64 用 `x64` 模式，说双架构/both 用 `both` 模式。仅打单一架构时必须带 `--mac dmg zip --arm64` 或 `--mac dmg zip --x64`；`both` 用 `--mac` 且不带架构参数。
- 在 arm64 主机上打 x64/both 需先 `pnpm install:release`；不要用于 arm64 默认快速打包（会多装 x64 原生依赖）。
- 打包前必须检查 `out/orcad-template` 存在且与当前源码兼容（见第 5 步）；`electron-builder` 命令必须带 `ORCA_REQUIRE_ORCAD_TEMPLATE=1`，缺模板时停止并告诉用户，不能静默打出缺远程服务端的包。
