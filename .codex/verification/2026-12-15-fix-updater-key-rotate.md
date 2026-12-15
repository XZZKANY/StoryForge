## 2026-12-15 换自动更新签名密钥

- 背景：作者出 0.2.6 时，`release-build.mjs` 报 `incorrect updater private key password`，作者忘了旧私钥 `~/.storyforge-updater/storyforge-updater.key`（密钥 id `D30F0EF64F15504C`）的密码，找不回。作者拍板换新钥。
- 新钥由作者自己在终端生成：`tauri signer generate -w ~/.storyforge-updater/storyforge-updater-2.key`，带新密码。我只读了 `.pub`：密钥 id `20EC780AEBD47B79`；私钥文件只看了首行注释（`rsign encrypted secret key`，确认是加密的），没读内容。旧钥文件留着没删。
- 从 origin/master `67934c67`（0.2.6 版本号已合）开分支 `fix/updater-key-rotate`。改动：
  - `apps/desktop/src-tauri/tauri.conf.json`：`plugins.updater.pubkey` 换成新公钥（解码后注释为 `minisign public key: 20EC780AEBD47B79`）。
  - `apps/desktop/scripts/release-build.mjs` 与 `release-build.test.mjs`：默认私钥路径改成 `storyforge-updater-2.key`。
  - `docs/operations/release-checklist.md`：密钥 id 与默认路径改成新钥，记下这次换钥与「旧钥不再用来签」。
  - 四个文件都是 LF，改后无 `\r`。
- 影响：0.2.4、0.2.5 只认旧钥，经应用内更新下载 0.2.6 会在核对签名时失败，必须手动装一次 0.2.6；0.2.6 起认新钥。更新说明（`output/release-0.2.6/release-notes.md`，不入库）开头与「升级」一节已改成这一版要手动安装，英文摘要同改。

## 跑了什么

日志在发版工作树 `output/release-0.2.6/rekey/`（不入库）。`CARGO_TARGET_DIR` 指主仓库 `apps/desktop/src-tauri/target`（隔离安装与升级冒烟用工作树自己的 `.tauri-target-install-smoke`）。每步前确认没有 `storyforge-desktop.exe` 在跑。

- `npm --prefix apps/desktop run test:release` EXIT=0：10 tests / 10 pass（含默认私钥路径、密钥 id 解析、`tauri.conf.json` 公钥格式）。
- `pnpm verify` EXIT=0，180s：project-core 48；引擎 14351 passed + 2 skipped；前端 2850 passed；三个浏览器回归通过。
- 前端构建 EXIT=0；`test:rust` EXIT=0：222 passed、1 ignored（含 `app_update.rs` 里核对配置公钥格式的测试）。
- 发行版 exe 重编 EXIT=0，SHA256 `b460efcf7fc3f1bc4ef4fada7e15fdec5b5e6017d79420b3515d1d16688f8d63`；发行版冒烟 EXIT=0。
- 隔离安装 EXIT=0，149s：隔离包 SHA256 `3cc38a9ed5dbca8d67582a1aae541d4894d2bb5fff2d2de8aab91f0090632b22`；installDirectoryRemoved / uninstallRegistryRemoved 为 true。
- 升级冒烟 EXIT=0，257s：0.0.1 started → ready-to-restart → restart-clicked → 0.0.2 started → up-to-date；installedExecutableMatchesCandidate、manuscriptPreserved 为 true；engineDatabasePreserved 为 baseline-did-not-create-it（与以往相同）。跑完删了 `%TEMP%\StoryForge Shadow Git Install Smoke-0.0.2-updater-WHgGog`（只有一个测试安装包）。
- 作者装机版（0.2.5）与 `%LOCALAPPDATA%\com.storyforge.ide\` 下的库文件：与 12-14 跑前的记录逐行一致。

## 没覆盖

- 升级冒烟用一次性密钥，验证的是更新流程，不是这把新钥。新钥要在作者出包时由 `release-build.mjs` 核对签名的密钥 id 与 `tauri.conf.json` 一致才算确认；经 GitHub 真实发布用新钥升级，要等 0.2.6 → 0.2.7 才能走。
- 0.2.5 下载 0.2.6 时签名核对失败的界面表现没有实测。
- 真宿主探针没重跑：这次只换了更新公钥与出包脚本，不涉及引擎与宿主的接口。
