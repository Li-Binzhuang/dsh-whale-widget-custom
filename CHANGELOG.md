# Changelog

本文件记录 `dsh-whale-widget-custom` 分支相对上游的变化。上游历史见 [上游仓库](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget)。

## 0.5.0-custom.1 — 2026-12-22

- **Codex 额度**：读取 `~/.codex/sessions` 的本地会话与 `rate_limits` 快照，展示 5h / 周窗口的已用百分比；无需添加 Codex 模型即可在顶部显示。
- **Kiro 额度**：优先读取 Kiro CLI 的本地登录态，调用 Kiro 官方额度接口（OIDC 刷新 + `Get-Usage-Limits`）；读不到时回退到 Kiro IDE 的本地用量快照。支持展示 Credit 已用 / 总量、重置日期与套餐名。
- **顶部两个额度位（原生泡泡模块）**：在「小鲸鱼记账 → 模型」里可选任意两个来源（DeepSeek / Codex / Kiro / 任意自定义模型）；在泡泡编辑器里添加 `top1` / `top2` 原生模块（顶部额度 1/2）即可作为泡泡内容排版。配置存 `.dshw-api.json` 的 `topSlots`。
- 新增 `Kiro（本地额度）` 厂商模板（kind=kiro），可在模型列表里单独查看；「测试连通性」返回本地额度摘要。
- 新增原生气泡模块 `top1` / `top2`，支持 `{top}` / `{top_short}` / `{top_name}` 占位符；`topSources` 更新时已打开的泡泡会就地刷新。

## 0.4.3-custom.1 — 2026-12-22

基于上游 v0.4.0 的个人定制分支，整理为公开的脱敏版本。

### 新增 / 改进

- 新增「挂件主余额来源」：可在 DeepSeek 官方与任意自定义模型之间切换（`primary` 字段，界面入口在「小鲸鱼记账 → 模型」顶部）。官方与自定义来源各自缓存，互不污染。
- 自定义模型新增可选的 `cost` 账单接口：按北京时间当天拉取准确「今日已用」，失败时自动回退到余额差估算；`{guid}` 来自余额接口返回的账号 id。
- 请求头支持 `model.params` 占位符（如 `X-Organization: {org}`），与原有 `{key}` 一起使用。
- HTTP 4xx/5xx 错误会带出业务层 `msg` / `message`；「测试连通性」缺少探活地址时给出更明确的提示。
- 挂件余额标题显示当前来源（`剩余 · <来源>`），今日已用统一显示为 `已用 ¥x`；模型行在接口给出总量时显示 `剩余 / 预算`。
- 更新检查改为读取本仓库 `main` 分支的 `package.json`。

### 脱敏 / 移除

- 移除个人环境专用的厂商模板、内网接口地址、浏览器登录态读取与自动续期逻辑。
- 移除对应的「token 失效 → 去续期」前端入口与私有地址。
- 移除 npm registry / npm CLI 更新检查（本分支不发布 npm）。

### 说明

- 包名改为 `dsh-whale-widget-custom`，避免与上游 `dsh-whale-widget` 或其它本地分支同名冲突；同一 profile 仍只能安装一个小鲸鱼插件（路由共用 `/dsh-whale/*`）。
