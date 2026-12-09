# ai-autopilot

Xallor 的 AI 运营自动化仓库。用多个专职 Bot 把重复运营工作做成可调度的生产线。

当前第一套生产线是微信公众号 **《每日 AI 动态快报》**：情报采集 → 选题初稿 → 排版配图 → 审核发布。

## 阅读入口

| 文档 | 说明 |
| --- | --- |
| [docs/wechat-oa/README.md](docs/wechat-oa/README.md) | 体系总览：目标、小管管家、每日流程、交付协议 |
| [docs/wechat-oa/bots/情报搜集官.md](docs/wechat-oa/bots/情报搜集官.md) | 采集、去重、留源 |
| [docs/wechat-oa/bots/公众号内容主编.md](docs/wechat-oa/bots/公众号内容主编.md) | 核验、选题、写初稿 |
| [docs/wechat-oa/bots/微信公众号编辑员.md](docs/wechat-oa/bots/微信公众号编辑员.md) | 润色、排版、封面配图 |
| [docs/wechat-oa/bots/公众号运营.md](docs/wechat-oa/bots/公众号运营.md) | 终审、预览、人工授权后发布 |

小管是大管家，不写稿、不采集、不排版、不发布。职责写在体系总览里，不单独占一份 Bot 文档。

## 仓库结构

```
ai-autopilot/
├── README.md
└── docs/
    └── wechat-oa/          # 微信公众号每日快报生产线
        ├── README.md       # 总览
        └── bots/           # 四个干活 Grok Bot 的分工定位
```

## 原则

- 只做每日快报，不另开深度栏目。
- 审核通过不等于正式群发；群发必须人工授权。
- 事实、观点、推论分开；技术准确性优先于传播效果。
