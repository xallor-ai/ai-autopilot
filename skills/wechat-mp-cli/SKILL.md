---
name: wechat-mp-cli
version: "1.0.12"
description: "WeChat Official Account CLI. Follow upstream skill for commands; this file only adds ai-autopilot role split."
license: MIT
metadata:
  requires:
    bins: ["wechat-mp-cli"]
    min_version: "1.0.12"
  upstream: "https://github.com/fatecannotbealtered/wechat-mp-cli/blob/main/skills/wechat-mp-cli/SKILL.md"
---

# wechat-mp-cli（本仓库）

安装与全部命令用法以上游 Skill 为准：

https://github.com/fatecannotbealtered/wechat-mp-cli/blob/main/skills/wechat-mp-cli/SKILL.md

先 `wechat-mp-cli context|doctor|reference --compact`，写操作走 `--dry-run` → `--confirm`。精确 flag 以 `reference` 为准。

本仓库钉死 `@fateforge/wechat-mp-cli@1.0.12`（根目录 `npm install` 后用 `npx wechat-mp-cli`）。环境变量见 `.env.example`。

叠加约束，不要改上游流程：

| 角色 | 用 Skill 里的哪些命令 |
| --- | --- |
| 小管 | `setup` / `doctor` / 代理 / `token`。不 `draft`、不 `publish`、不群发 |
| 运营 | 图文 `draft create`；人工授权后 `publish submit` / `publish status` |

- 当前没有贴图（`newspic`）命令，不要硬发。
- 默认禁止 `message mass *`。
- `publish submit` 的 Skill `--confirm` 不能代替人工发表授权。
