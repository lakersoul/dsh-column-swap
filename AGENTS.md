# dsh-column-swap

无构建纯 JS 的 DSH Web 客户端插件（`lib/index.js` 宿主空壳 + `lib/client.js` 浏览器半边），用于将 DSH 原生右列与智能体对话栏对调并保留各自宽度。

> 若工作区根目录存在未跟踪的 `AGENTS.local.md`，本地维护会话请一并读取。

## 硬约束

- **零第三方耦合**：只依赖 DSH 自身锚点（权威清单见 `README.md` 的「依赖的宿主接口」表），不得引入、调用或探测 `dsh-better-sidebar` 等右列占位插件。
- **宁可失效，不写坏布局**：`splitTracks()` 只接受三轨内联 `grid-template-columns`；锚点或轨道形状不匹配时整体不动作，不加启发式猜测或兜底探测。
- **默认关闭且不持久化**：所有布局覆写与指针镜像必须受 `[data-dsh-swap-on]` 门控；关闭态保持原生列序与拖拽行为。
- **单通道挂载**：同一 profile 严禁同时启用 `dsh.profile.bundles` 与手动 `cordis.patch.yml` 段，否则双 Loader 源会导致 `dsh-client-modules` 启动失败（`install.mjs` 会自动清理另一通道）。

## 开发与验证

- **语法检查**：`npm run check`（无构建步骤）。
- **改动生效**：`link:` 安装下改 `lib/` 刷新页面生效；改 `cordis.patch.yml` 由 profile 的 `patchReload: live` 热应用；改 `dsh.profile.bundles` 或切换挂载通道需重启 DSH。
- **运行时自检**：点击切换按钮后控制台输出 `gap 0px` 且 `template` 非 `none` 即健康；异常时插件会自动展开边界元素栈与边框明细。
- **DSH 升级适配**：按 `README.md` 的宿主接口表逐项核对上游变化；若帧内联轨道语法变更，只更新 `lib/client.js` 的 `splitTracks()` 并保持严格三轨校验。
