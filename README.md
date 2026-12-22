# Fleet Status Board · 舰队状态板

一个 Mira Agent Plugin（`extensions["pro.mira"]`，apiVersion 1），给小型服务器舰队做运维状态板：节点 / 线上服务的健康状态灯、KPI 汇总，以及一份存在插件本地存储里、可一键「标记巡检」或手动编辑的 JSON 快照。

面向的伙伴计划赛道：**P0-A 插件或模板**。

## 它做什么

- 一块仪表盘 UI（`pro.mira/ui/fleet-status.html`，单文件、自包含、无 CDN、无外部请求）：
  - 节点表：6 台（名称、角色、ONLINE/OFFLINE 状态灯、最近巡检时间）
  - 服务表：12 项（名称、端口、UP/DOWN 状态灯、最近巡检时间）
  - KPI 行：节点在线 x/6、服务在线 y/12、最近巡检时间
- 数据流：优先读插件本地存储 `space.storage` 的 key `fleet-data`；没有则回落到随包发布的脱敏快照（JS 常量）。
- 按钮：
  - **标记已巡检 · Mark checked now**：给所有行打当前时间戳并写回 `space.storage`，重新渲染。
  - **编辑快照 · Edit snapshot**：若宿主提供 `space.artifact.handoff(actionId)` 则尝试交接给智能体；API 不存在或失败时自动降级为页内 JSON 编辑框（可校验、写回存储）。
- 配色跟随宿主 CSS 变量（`--background` / `--foreground` / `--border` / `--primary` / `--font-sans`），深浅色主题自适应。

## 目录结构

```
plugin/fleet-status-board/
├── plugin.json                 # Agent Plugins 1.0 清单（pro.mira 扩展块）
├── pro.mira/
│   ├── ui/fleet-status.html    # 自包含 UI 页（inline CSS + vanilla JS）
│   └── assets/cover.png        # 封面（清单 cover 字段指向这里）
├── assets/cover.png            # 同一张封面的工作副本（1200x630）
├── README.md
└── .gitignore
```

## 安装 / 验证 / 上架

1. **校验**（本地即可，不需要 Mira 宿主）：
   ```sh
   ~/.mirasim/bin/mirasim-publish plugin check /path/to/fleet-status-board
   ```
   `check` 会校验 `plugin.json` 的 `extensions["pro.mira"]` 并干跑打包每个 UI 页（整包 ≤ 16 MB）。
2. **热挂载到本机 Mira**（开发用，300 ms watch 重载；宿主需支持插件）：
   ```sh
   ~/.mirasim/bin/mirasim-publish plugin dev /path/to/fleet-status-board
   ~/.mirasim/bin/mirasim-publish plugin dev --off   # 卸载
   ```
   也可以 `plugin pack <dir> [out]` 出干净自包含包，然后在 Mira 的 Settings › Plugins › Mira plugins › Add from local folder 装入。
3. **上架 Mira 市场**（平台不托管安装包：一个插件 = 一个公开 GitHub 仓库 + 版本标签）：
   - `plugin.json` 放仓库根目录；仓库加话题 **`mira-plugin`**；
   - 打标签 **`v0.1.0`**（与 `plugin.json` 的 `version` 一致）并推送；
   - 平台约 10 分钟扫一次带该话题的公开仓库，只取最新版本标签；急用可立即取：
     ```sh
     ~/.mirasim/bin/mirasim-publish plugin submit <owner/repo>   # 现在就来取
     ~/.mirasim/bin/mirasim-publish plugin status <owner/repo>  # 看审核状态
     ```
   - 每个版本先机审（schema / 包大小 / 密钥等）再由人审；审核结论无通知，用 `plugin status` 自查。改问题就发新版本号 + 新标签。

## 使用

安装后在 Mira 中打开 **Fleet Status Board / 舰队状态板** 页面（contributed app，`id: fleet-status`）：

- 首次打开：无本地存储时展示随包脱敏快照；
- 点「标记已巡检」：刷新全部时间戳并持久化到 `space.storage`（key `fleet-data`）；
- 点「编辑快照」：交接不可用时降级为页内 JSON 编辑器，直接改 `nodes` / `services` 数组保存。
  数据约定：节点 `status ∈ {ONLINE, OFFLINE}`，服务 `status ∈ {UP, DOWN}`，`lastCheck` 为 ISO 时间戳。

## 数据脱敏说明

- 内置快照来自真实舰队台账，但**已脱敏**：保留服务名 / 角色 / 端口，所有真实 IP 替换为 `100.x.x.x` 占位，域名与密钥 / Token 一律未包含；
- `altare-sg` 按源数据标记为 OFFLINE；
- 仓库与包内不含任何凭据、私钥、令牌（机审会拦 `secret` 命中）。

## Usage screenshot（占位）

Tom 将在此目录补充实际运行截图，随后在清单里可加 `screenshots` 字段引用：

- `assets/screenshot-01.png` — 默认打开（快照回落态，altare-sg OFFLINE）
- `assets/screenshot-02.png` — 「标记已巡检」后的时间戳更新
- `assets/screenshot-03.png` — 页内 JSON 编辑降级路径

## License

MIT

---

> **还没有 Mira？** 查看 [3 分钟上手 & 拿满 $15 新人礼指南](https://tomyiyi.github.io/mira-guide.html)（没邀请码只能领 $5，填 `3DBEVRV5` 多拿 $10，注册 7 天内可补填）。
