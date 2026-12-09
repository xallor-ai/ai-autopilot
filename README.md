# ai-autopilot

Xallor 的 AI 运营自动化仓库。用多个专职 Bot 把重复运营工作做成可调度的生产线。

当前第一套生产线是微信公众号 **《每日 AI 动态快报》**：情报采集 → 选题初稿 → 排版配图 → 审核发布。

## 阅读入口

| 文档 | 说明 |
| --- | --- |
| [docs/wechat-oa/README.md](docs/wechat-oa/README.md) | 体系总览 |
| [日报模板](docs/wechat-oa/templates/daily-brief-v1/README.md) | 内容母版、每日指令、交接单与 HTML 样式 |
| [2026-12-09 示例](docs/wechat-oa/examples/2026-12-09/README.md) | 完整 HTML、对应 Markdown、元数据与检查记录 |
| [docs/wechat-oa/小管.md](docs/wechat-oa/小管.md) | 大管家：接通微信，用法见 Skill |
| [skills/wechat-mp-cli/SKILL.md](skills/wechat-mp-cli/SKILL.md) | 本仓库叠加约束；命令以上游 Skill 为准 |
| [docs/wechat-oa/bots/情报搜集官.md](docs/wechat-oa/bots/情报搜集官.md) | 采集、去重、留源 |
| [docs/wechat-oa/bots/公众号内容主编.md](docs/wechat-oa/bots/公众号内容主编.md) | 核验、选题、写初稿 |
| [docs/wechat-oa/bots/微信公众号编辑员.md](docs/wechat-oa/bots/微信公众号编辑员.md) | 润色、排版、封面配图 |
| [docs/wechat-oa/bots/公众号运营.md](docs/wechat-oa/bots/公众号运营.md) | 终审、预览、人工授权后发布 |

小管是大管家：调度四个干活 Bot，并负责把 `wechat-mp-cli` 接通微信。不写稿、不采集、不排版、不发布。

## 仓库结构

```
ai-autopilot/
├── package.json                 # @fateforge/wechat-mp-cli@1.0.12
├── skills/wechat-mp-cli/SKILL.md
└── docs/wechat-oa/
```

## 原则

- 只做每日快报，不另开深度栏目。
- 当前只接通图文（`news`）；贴图待 CLI 支持后再发。
- 文章封面用固定模板，不每天重画。
- 审核通过不等于发表，发表不等于群发；群发必须单独授权。
- 微信客户端：`npx wechat-mp-cli`（小管接通，运营发草稿/发表）。
- Grok 虚拟机经固定 IP 的 SOCKS 访问微信。密钥不进仓库。
- 事实、观点、推论分开；技术准确性优先于传播效果。
