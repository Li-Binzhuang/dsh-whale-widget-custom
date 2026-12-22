# Changelog

本文件记录 `dsh-whale-widget-custom` 分支相对上游的变化。上游历史见 [上游仓库](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget)。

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
