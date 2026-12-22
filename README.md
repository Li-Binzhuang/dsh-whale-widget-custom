# DSH 小鲸鱼记账挂件 · 个人定制版

![DSH 小鲸鱼记账挂件](assets/DSH2.png)

DeepSeek Harness（DSH）Web 界面右下角的常驻小鲸鱼挂件：显示余额、今日已用、每轮对话消耗，支持自定义泡泡、音效、角色与多厂商余额/额度。

本仓库是 [MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget) 的**个人定制分支**（包名 `dsh-whale-widget-custom`），在上游 v0.4.x 的基础上增加了「挂件主余额来源切换」「自定义计费接口」等通用改进。

> **脱敏说明**：本仓库是公开的通用定制版，不包含任何个人环境专用的内网接口或浏览器 cookie 读取逻辑。Codex / Kiro 额度只读取本机公开客户端（Codex CLI、Kiro CLI/IDE）的本地数据并调用其官方接口；个人环境专用集成只保留在使用者本机，不随仓库分发。
>
> 上游的完整功能说明、视觉参数与故障排查见 [上游 README](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget#readme)。

## 与上游的差异

- **挂件主余额可切换**：鲸鱼主数字（以及 `{balance_ds}`、余额预警）可以选择 DeepSeek 官方余额，或任意一个自定义模型（例如自建中转站 / 网关）。入口：`小鲸鱼记账 → 模型 → 挂件主余额`；配置落在本机 `$DSH_HOME/.dshw-api.json` 的 `primary` 字段。官方路与自定义路各有独立缓存，来回切换不互相污染。
- **自定义模型支持「今日已用」账单接口**：除余额接口外，模型可配置可选的 `cost` 接口，按北京时间当天 0 点到现在拉取账单，得到比「余额差」更准确的今日已用；取不到时自动回退到余额差估算。
- **请求头占位符**：`auth` 头值除 `{key}` 外，还支持 `model.params` 里的标量占位符（如 `X-Org: {org}`），方便需要额外组织/项目请求头的厂商。
- **错误信息更明确**：HTTP 4xx/5xx 会带出业务层返回的 `msg`/`message`（截断并去除 HTML）；「测试连通性」在缺少探活地址时会说明缺的是哪一项。
- **挂件显示**：余额标题标注当前主余额来源（如 `剩余 · DeepSeek`），今日已用统一显示为 `已用 ¥x`；自定义模型给了总量时显示 `剩余 / 预算`。
- **Codex 额度**：读取本机 `~/.codex/sessions` 的会话统计与 `rate_limits` 快照，显示 5h / 周窗口已用百分比；无需在模型列表里先添加 Codex 模型。
- **Kiro 额度**：优先读取本机 Kiro CLI 登录态并调用 Kiro 官方额度接口（OIDC 刷新 + `Get-Usage-Limits`）；读不到时回退到 Kiro IDE 的本地用量快照。显示 Credit 已用 / 总量、重置日期与套餐名。
- **顶部两个额度位（原生泡泡模块）**：在「小鲸鱼记账 → 模型」里选择任意两个来源（DeepSeek / Codex / Kiro / 任意自定义模型）；在泡泡编辑器的模块调色板添加「顶部额度 1 / 顶部额度 2」模块，即可作为原生泡泡内容排版（可拖拽、改字号/颜色/模板）。
- **更新检查**：改为检查本仓库 `main` 分支的 `package.json`，不再查询上游 npm 包，避免误报版本。
- **移除环境专属集成**：本仓库不包含私有厂商模板、私有地址与浏览器 cookie 读取逻辑。

## 安装

### DSH Web（`dsh web`）

从 GitHub 安装：

```bash
dsh plugin --profile web add github:Li-Binzhuang/dsh-whale-widget-custom
```

或本地开发（在本仓库根目录，即 `package.json` 所在目录）：

```bash
dsh plugin --profile web add link:.
```

安装后重启 `dsh web`，再刷新浏览器页面。

> ⚠️ **同一 profile 只能安装一个「小鲸鱼」插件**：`dsh-whale-widget`、`dsh-whale-widget-custom` 以及其它小鲸鱼分支都注册 `/dsh-whale/*` 路由，同时安装会冲突。装本插件前先移除已有的那个：
>
> ```bash
> dsh plugin --profile web remove dsh-whale-widget
> # 若安装过其它小鲸鱼分支，也请先 remove
> ```

### 官方桌面端（Electron 客户端）

桌面端使用 `desktop` profile，`dsh plugin` 命令行不适用。请在桌面端会话里让 DSH 用宿主内置的 `plugin_manager` 安装 `github:Li-Binzhuang/dsh-whale-widget-custom`，安装后按提示完全退出并重开客户端。

### 安装后验证

```bash
dsh --profile web --dump-config | grep -i whale
```

`/dsh-whale/*` 路由默认有 DSH 浏览器信任栅栏，未带会话的裸 `curl` 返回 401/403 是预期行为；在浏览器里打开界面右下角出现挂件即正常。

## 配置：自定义余额 / 计费接口

以下配置都通过界面或本机 `$DSH_HOME/.dshw-api.json` 管理，**不会进入仓库**。密钥只存 DSH 凭据服务，配置文件里只保存凭据名。

### 顶部两个额度位（原生泡泡模块）

在 `小鲸鱼记账 → 模型` 里，「挂件主余额」下方有两个下拉框：`顶部额度 1` / `顶部额度 2`。可选：

- `不显示`
- `DeepSeek（官方）`
- `Codex`：读本机 `~/.codex/sessions` 的 `rate_limits`（5h / 周窗口）
- `Kiro`：读本机 Kiro CLI 登录态（调官方额度接口）或 Kiro IDE 本地用量缓存
- 任意已添加的自定义模型（显示其余额 / 厂商额度 / 手动额度）

两个位置不能选同一个来源。然后在「泡泡编辑器 → 模块调色板」里添加 **顶部额度 1** / **顶部额度 2** 两个原生模块（和余额、今日已用、plan 模块一样），它们会出现在泡泡内容里，可拖拽排序、调字号/颜色/底色/模板。模块类型是 `top1` / `top2`，可用占位符：

- `{top_short}`：紧凑摘要（默认模板，如 `Codex 5h 96% · 周 15%`、`Kiro Credit 0% (0/1000)`）
- `{top}`：完整摘要（含套餐名、重置日期等）
- `{top_name}`：来源名称（如 `Codex` / `Kiro` / 模型名）

两个模块默认字号 2、模板 `{top_short}`，避免把泡泡内容区撑高；可在模块编辑器里调大字号 / 改模板。没在泡泡里添加这两个模块时，泡泡内容与旧版完全一致。

等价配置（`$DSH_HOME/.dshw-api.json`）：

```json
{
  "topSlots": ["codex", "kiro"]
}
```

- 空字符串表示该位置不显示；`deepseek`、`codex`、`kiro` 是保留 id，其余为自定义模型 id。
- Codex 统计默认只在「添加了 Codex 模型」或「顶部选了 Codex」时启用；`$DSH_HOME/.dshw-size.json` 的 `codexStatsOn: false` 可彻底关闭扫描。
- Kiro 不需要 API key：优先读 Kiro CLI 的 `data.sqlite3` 登录态（OIDC refresh_token 换 access_token，再请求 Kiro 官方额度接口），刷新后的 token 只存本机 `$DSH_HOME/.dshw-kiro.json`（0600），不写回 Kiro 的库；没有 CLI 登录态时回退到 Kiro IDE 的 `state.vscdb` 用量快照（可能不是最新）。

### 1. 挂件主余额来源

在 `小鲸鱼记账 → 模型` 顶部的「挂件主余额」下拉里选择：

- `DeepSeek（官方）`：使用官方余额与 DeepSeek 账本（默认）。
- 某个自定义模型：主数字使用该模型的余额接口，今日已用使用它的 `cost` 接口或余额差。

等价配置（`$DSH_HOME/.dshw-api.json`）：

```json
{
  "primary": "your-model-id"
}
```

`primary` 为空、缺失或指向已删除的模型时，自动回落到官方 DeepSeek。

### 2. 自定义模型（自定义 HTTP）

在「小鲸鱼记账 → 模型」里添加模型，厂商模板可选「自定义 HTTP」（或任意需要覆盖的模板），填写余额接口、字段路径与凭据名。余额接口示例：

```json
{
  "balance": {
    "url": "https://api.example.com/account/balance",
    "auth": "Bearer {key}",
    "json": {
      "remaining": "data.remaining",
      "total": "data.total",
      "used": "data.used",
      "id": "data.accountId"
    }
  }
}
```

### 3. 可选的今日账单接口（`cost`）

模型可以额外配置 `cost`，宿主会用北京时间当天 0 点到当前时刻去请求它。若拿不到数，自动回退到余额差估算。

```json
{
  "cost": {
    "url": "https://api.example.com/account/usage",
    "auth": "Bearer {key}",
    "method": "POST",
    "body": "{\"accountId\":\"{guid}\",\"start\":\"{startMs}\",\"end\":\"{endMs}\"}",
    "json": {
      "list": "data.items",
      "type": "COST",
      "sum": "amount"
    }
  }
}
```

- `{guid}` 来自余额接口 `balance.json.id` 解析出的账号 id。
- `{startMs}` / `{endMs}` 由宿主按北京时间当天 0 点与当前时间填入（毫秒时间戳）。
- `json.list` 指向条目数组，`json.type` 是条目里的类型字段值（如 `monitorType`），`json.sum` 是金额字段；同一类型的条目会被求和。
- 接口失败不影响主余额链路。

### 4. 请求头占位符

`auth` 支持分号分隔的多个头，头值里可使用 `{key}` 与 `model.params` 的标量键：

```json
{
  "auth": "Authorization:Bearer {key};X-Organization:{org}",
  "params": { "org": "your-org-id" }
}
```

## 仓库结构

```text
dsh-whale-widget-custom/
├── package.json              # 插件元数据（name = dsh-whale-widget-custom）
├── cordis.patch.yml          # bundle 挂载声明
├── icon.png                  # 插件列表图标
├── lib/
│   ├── index.js              # 宿主侧插件（路由 + 记账 + 设置服务）
│   └── accounting.mjs        # 记账内核（定点金额运算 + 余额观测/校正账本）
├── assets/
│   ├── whale-widget.js       # 前端挂件本体
│   └── ...                   # 图片 / 音效 / 内置泡泡图
├── PROVENANCE.md             # 素材来源与许可范围
├── CHANGELOG.md              # 本分支变更记录
└── .github/workflows/ci.yml  # 语法 / 版本一致性检查
```

运行时数据都在 `$DSH_HOME`（默认 `~/.dsh`），不随仓库分发：`.dshw-*.json`、`whale-roles/`、`whale-audio/`、`whale-bubble-imgs/` 等。其中 `.dshw-kiro.json` 是 Kiro OIDC token 缓存（权限 0600，含 token，**不要提交或分享**）。

## 更新与维护

### 同步上游更新

```bash
# 首次添加上游
git remote add upstream https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget.git

# 查看上游新提交并合并
git fetch upstream
git log --oneline HEAD..upstream/main
git merge upstream/main
```

合并后重点检查：

1. 本分支的自定义改动是否仍在（主余额来源、`cost` 接口、请求头占位符、更新检查源）。
2. 本仓库不应出现任何私有环境信息（内网地址、私有厂商名、浏览器 cookie/凭据读取逻辑）。
3. 运行检查：`node --check lib/index.js && node --check lib/accounting.mjs && node --check assets/whale-widget.js`。
4. 更新版本号（见下）并提交。

### 版本号

版本号同时出现在三处，必须一致：

- `package.json` 的 `version`
- `lib/index.js` 的 `BUILD_VERSION`
- `lib/index.js` 里两处 payload 的 `version: '…'` 字面量

当前版本为 `0.5.0-custom.1`。

### 本地调试

- 改前端 `assets/whale-widget.js`：宿主按 mtime 热读取，浏览器硬刷新即可。
- 改宿主 `lib/index.js` / `lib/accounting.mjs`：重启 `dsh web`。
- 安装/更新后若插件不出现：确认 `dsh --profile web --dump-config` 里能看到 `dsh-whale-widget-custom`，并检查是否有其它小鲸鱼插件争用路由。

### 发布到 npm（可选）

本仓库默认不发布 npm，更新检查走 GitHub。若以后要发布：

1. 去掉 `package.json` 里的个人仓库字段或改成实际地址。
2. 确认 npm 包名可用，并按上游 `publish.yml` 的方式配置 Trusted Publishing。
3. 同时调整 `lib/index.js` 里的 `UPDATE_SOURCES` 与 README 安装命令。

## 许可与致谢

- **代码**：MIT License，见 [LICENSE](LICENSE)。上游版权归 MeteorNOX，本分支修改归 Li-Binzhuang。
- **美术素材**：`assets/` 与 `icon.png` 不在 MIT 覆盖范围内，按上游 [PROVENANCE.md](PROVENANCE.md) 的说明「原样提供」，仅用于运行本插件；如涉及权利问题请按该文档联系处理。
- 感谢上游作者 **MeteorNOX** 及所有贡献者。本仓库只是个人定制分支，完整功能与问题反馈请优先参考上游文档。
