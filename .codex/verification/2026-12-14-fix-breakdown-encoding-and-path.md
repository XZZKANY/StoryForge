# 验证记录：fix/breakdown-encoding-and-path

开分支日期：2026-12-14

对应 issue：#617（GBK / GB18030 原书按 UTF-8 解码后章节丢失）、#618（拆书报告恢复向宿主读口传相对路径）。

## 改了什么

- `packages/engine/src/readPort.ts`（新增 `decodeUtf8OrGb18030`，引擎解码只许在这个文件里）与 `packages/engine/src/kernel/bookBreakdown.ts`：拆书读 TXT / Markdown 参考书时，严格 UTF-8 解不开、宽松解出来替换符又占到 1% 以上的，按 GB18030 解；只有零星坏字节的仍按 UTF-8（否则损坏的 UTF-8 会被整份读成乱码）。`.json` 不变。
- `apps/desktop/frontend/src/components/app/useBookBreakdown.ts`：重新打开作品恢复拆书报告时，先把 `.storyforge/analysis/book-breakdown.json` 拼成作品内绝对路径再交给宿主读口。原来传的是相对路径，宿主按进程当前目录解析，启动目录不是作品目录时读不到，表现为「没有报告」。

没有改提示词、帧契约、数据形状、引擎库 schema、宿主代码。golden 没有改。

## 跑了什么

在 C 盘全新克隆 `C:\Users\kanye\sf-direction` 上（基于 master `1636d5d0`）：

- 引擎 `vitest run src/kernel/breakdown.test.ts src/kernel/breakdownBudget.test.ts`：通过（含新增 2 条：GBK 参考书解出两章；带零星坏字节、且字节恰好也能按 GBK 读的 UTF-8 仍按 UTF-8）。
- 前端 `tests/project-breakdown-state.test.tsx`、`tests/project-breakdown-lifecycle.test.tsx`：通过（含新增 1 条：报告按作品内绝对路径读）。
- 变异对照（改完无条件还原，逐个确认文件字节与改前一致）：
  - 去掉 GB18030 回退 → 引擎测试红。
  - 去掉「零星坏字节仍按 UTF-8」的判断 → 引擎测试红。
  - 读报告改回相对路径 → 前端测试红。
- `pnpm run lint`：EXIT=0（0 errors，2 条既有 warning）。
- `pnpm run test:engine`（引擎类型检查 + 全套）：117 files / 14351 passed + 2 skipped，EXIT=0。
- 前端 `npm run typecheck`：EXIT=0。
- 前端 `tests/source-standards.test.ts`、`tests/project-breakdown-state.test.tsx`：27 passed。第一版把 `new TextDecoder` 写在 `bookBreakdown.ts` 里，被源码标准「引擎只在 readPort.ts 里解码」拦下，已挪进 `readPort.ts`。
- 前端全套单测在这个克隆上跑过一次：2841 条里 2 条红。一条是上面说的源码标准（已修）；另一条 `tests/agent-contract-generation.test.ts` 是本机 git `core.autocrlf=true` 把生成文件检出成 CRLF 造成的，与本改动无关，CI 上以 CI 结果为准。
- `git diff --numstat` 与 `--ignore-all-space --numstat` 一致，没有行尾噪声；四个文件改后仍是纯 CRLF。

## 没跑的 / 没覆盖的

- `pnpm verify` 的三个浏览器回归、Rust 测试、Tauri 冒烟、真宿主探针本地没跑；完整 `pnpm verify` 由 PR 的 CI 跑。
- #618 的修复没有在真宿主上点穿：单测用的是读口替身，只证明传给读口的是绝对路径。
- GB18030 解码依赖运行环境的 `TextDecoder('gb18030')`：Node 上测过；WebView2 没有实测。
- 没有处理 UTF-16 的参考书（含 NUL 字节，现有逻辑会报「文件不是可解析文本」）。
- #617 里提到的「解析成 1 章后提示去配置模型」的文案没有改。
- 按 GB18030 解是猜测：其他编码（如 Big5）的文件如果恰好也是合法的 GB18030 字节，会被读成乱码而不报错。
