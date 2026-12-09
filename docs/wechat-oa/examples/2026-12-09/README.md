# 1. 每日 AI 动态快报：2026-12-09 示例

本例展示[日报模板 v1](../../templates/daily-brief-v1/README.md)填充后的完整文章，共9条动态、3条解读和10个来源。它是保留具体日期的待审示例，不是实时资讯接口或已发布稿。

## 1.1 文件用途

| 文件 | 用途 |
| --- | --- |
| [article.html](article.html) | 完整 HTML 页面，下载后可直接在浏览器打开；包含字符编码与手机 viewport |
| [article.body.html](article.body.html) | 同一篇文章的内联样式正文片段，供图文编辑流程使用 |
| [article.md](article.md) | 对应 Markdown 正文，便于编辑和审阅 |
| [metadata.json](metadata.json) | 文章标题、摘要、信息截止时间、条数、来源与状态；不是微信 API 请求体 |
| [review.md](review.md) | 来源核验说明、本地检查结果和未完成项 |

文章标题在 HTML 的 `title` 与元数据中，页面内展示栏目、日期和导语；Markdown 顶部同时保留标题与导语。摘要只存在于元数据。HTML 正文的来源短标和 Markdown 的方括号编号指向同一份文末来源列表。

## 1.2 查看与复用

直接打开 `article.html` 查看排版，或在仓库根目录运行 `python -m http.server 8000 --bind 127.0.0.1`，访问 `http://127.0.0.1:8000/docs/wechat-oa/examples/2026-12-09/article.html`。此步骤只预览本地文件，不连接微信。

制作下一期时，从[内容母版](../../templates/daily-brief-v1/editorial-template.md)和[HTML 模板](../../templates/daily-brief-v1/wechat-template.html)开始，更新情报、来源、日期和正文，不直接把本例日期改成当天。正文完成后同步 HTML、Markdown 与元数据，保留当期核验记录。

## 1.3 当前完成范围

本例截止时间为北京时间2026年12月9日20:27，收录12月8—9日动态，并补充12月发布的报告；不是严格的滚动24小时样本。没有合适新素材的基础设施分类已省略。

本地检查已完成，微信真实预览尚未进行；固定封面、贴图文案与卡片尚未配置。来源[7]的直接访问及报告更新日期仍需复核，详见检查记录。新闻事实和分析也须经过主编及运营正式审核后才可进入发布流程。本例不包含发布授权，也未创建微信草稿、发表或群发。
