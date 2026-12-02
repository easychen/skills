# Skills

个人 Agent Skills 统一目录。所有 skill 都遵循 [Agent Skills](https://agentskills.io) 规范（含 `SKILL.md`），可通过 [`npx skills add`](https://skills.sh) 安装到 Claude Code、Codex、Cursor 等 75+ Agent。

## 安装

```bash
# 交互式安装本仓库的 skill（会列出全部 skill 供选择）
npx skills add easychen/skills

# 只装某一个
npx skills add easychen/skills --skill ask4me
npx skills add easychen/skills --skill sudoboard
npx skills add easychen/skills --skill serverchan
npx skills add easychen/skills --skill cve-daily
npx skills add easychen/skills --skill opc-orchestrator

# 装全部
npx skills add easychen/skills --skill '*' -y
```

### Claude Code 插件 Marketplace 方式

本仓库带有 `.claude-plugin/marketplace.json`，因此也可以作为 Claude Code 插件市场使用：

```text
# 在 Claude Code 里执行
/plugin marketplace add easychen/skills
/plugin install ask4me@easychen-skills
/plugin install sudoboard@easychen-skills
/plugin install serverchan@easychen-skills
/plugin install cve-daily@easychen-skills
/plugin install opc@easychen-skills
```

marketplace.json 里逐个声明了 skill 路径，`skills` CLI 与 Claude Code 都会按清单精确发现，不依赖目录层级约定。

## 目录结构

```
skills/
├── ask4me/         # Human-in-the-Loop：确认 / 选择 / 填表
├── sudoboard/      # SudoBoard 数据看板
├── serverchan/     # Server 酱消息推送
├── cve-daily/      # 每日 CVE 影响核对与推送
├── opc/            # OPC 一人公司方法论（9 个子 skill）
├── assets/         # README 截图
└── .claude-plugin/marketplace.json   # Claude Code 插件市场清单
```

## Skill 索引

### ask4me

- **目录**：[`ask4me/`](./ask4me/)
- **服务端**：[easychen/ask4me](https://github.com/easychen/ask4me)
- **说明**：通过 Ask4Me 让真人确认、选择或填写表单，并等待最终结果（Human-in-the-Loop）。默认使用公共试用服务（`https://ask.app.ft07.com`，邀请码 `askd-2026`），装完即用：首次运行自动生成 key，唯一需要配置的是 ServerChan SendKey；试用服务不稳定，正式使用可自建。支持多用户 API key、ServerChan 推送和可选端到端加密（E2EE）。自带零依赖 Node 客户端脚本，能生成 key、发送按钮/输入/JSON Forms 请求、等待结果、解密回答，并每日检查 skill 更新。面向其他用户的接入话术见 [`ask4me/INSTALL_PROMPT.md`](./ask4me/INSTALL_PROMPT.md)。

### sudoboard

- **官网**：<https://sudo.ft07.com/>
- **目录**：[`sudoboard/`](./sudoboard/)
- **说明**：为当前项目创建 SudoBoard 数据看板（可视化数据面板 / 电视大屏）。SudoBoard 把电视大屏变成"数据落地页"：Agent 负责配置数据源、编写 JSX 展示模板，在本地生成高保真 HTML 预览并打开浏览器迭代；确认后一键部署——同步到 SudoBoard App（局域网设备，适合挂在办公室/门店电视上），或直接部署到 Cloudflare（自带后端，连 App 都不用装）。内置 ECharts 图表、多主题（浅色/深色）、自动刷新与轮播，适合门店信息屏、客服指挥墙、团队 KPI 大屏、排队叫号屏等场景。

| 门店信息屏（浅色主题） | 客服指挥墙（深色主题） |
|---|---|
| ![门店信息屏](assets/sudoboard-store.png) | ![客服指挥墙](assets/sudoboard-command-center.png) |

### serverchan

- **目录**：[`serverchan/`](./serverchan/)
- **来源**：[easychen/serverchan-skill](https://github.com/easychen/serverchan-skill)
- **说明**：通过 Server 酱（方糖）向微信/App 推送消息通知，支持标题、Markdown 正文及 tags/short/channel 等可选参数，自动识别 Max（`scx-`）/ SC3（`sctp`）/ Turbo（`SCT`）SendKey。

### cve-daily

- **目录**：[`cve-daily/`](./cve-daily/)
- **说明**：每天把新公布的 CVE 和自有服务器组件版本对一遍，判断哪些真的影响、哪些已修，输出人话版风险清单并推送到微信（Server 酱）。默认增量模式（约 1 分钟），历史回填与全量重算需显式确认。数据源用 CVE 官方每小时增量 + CISA KEV + FIRST EPSS + 发行版公告，不需要任何 API key。

### opc（一人公司方法论）

- **目录**：[`opc/`](./opc/)
- **来源**：[easychen/opc-methodology](https://github.com/easychen/opc-methodology) 的 `skills/` 目录
- **子 skill**：

| Skill | 说明 |
|---|---|
| [`opc-orchestrator`](./opc/opc-orchestrator/) | 编排完整的一人公司工作流，串联所有 OPC skill |
| [`opc-niche-positioning`](./opc/opc-niche-positioning/) | 市场测绘 + 客户素描，寻找并定位利基市场 |
| [`opc-value-proposition`](./opc/opc-value-proposition/) | 为候选客群设计价值主张并选出最优方案 |
| [`opc-business-model-design`](./opc/opc-business-model-design/) | 精益画布 + 简化商业模式画布设计商业模式 |
| [`opc-mvp-designer`](./opc/opc-mvp-designer/) | 定义最小可行实验与 MVP |
| [`opc-conversion-loop`](./opc/opc-conversion-loop/) | 设计从触达、获客到成交的转化循环 |
| [`opc-asset-ops`](./opc/opc-asset-ops/) | 把可重复产出转化为可复利的资产 |
| [`opc-dashboard-review`](./opc/opc-dashboard-review/) | 轻量指标复盘经营健康度与瓶颈分析 |
| [`opc-resource-audit`](./opc/opc-resource-audit/) | 8 大类盘点创始人资源 |

## 新增 Skill

把新的 skill 目录（含 `SKILL.md`，frontmatter 至少要有 `name` 和 `description`）放进本仓库根目录或对应分组目录，然后：

1. 在上面的索引里加一行；
2. 在 `.claude-plugin/marketplace.json` 的 `plugins` 里登记（新建分组时）或往对应分组的 `skills` 数组里加路径。

改完可以本地验证：`npx skills add . --list`。
