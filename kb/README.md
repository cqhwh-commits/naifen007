# 锦宝成长知识库（/kb 目录）

家人端页面，手机优先，链接免登录访问。内容来自抖音育儿视频，由豆包工作解析后写入本目录。

## 文件说明

- `index.html`：页面本体（首页、月龄页、条目详情、搜索、我的）
- `data.json`：全部内容，页面启动时读取

## 内容录入流程

1. 把抖音视频链接发给豆包工作
2. 豆包解析成结构化草稿，在对话中展示
3. 审核通过后，豆包把条目追加到 `data.json` 的 `entries` 数组，并推送到 GitHub
4. GitHub Pages 自动更新，约 1 到 10 分钟后生效

## 条目字段

| 字段 | 说明 |
|---|---|
| id | 唯一编号，建议用日期加序号，如 20261215-01 |
| status | `published` 才会显示，`draft` 不显示 |
| title | 标题 |
| stage | 所属月龄，取 `stages` 中的 id |
| topics | 主题数组，取 `topics` 中的 id |
| summary | 核心观点 |
| steps | 具体做法，字符串数组 |
| cautions | 注意事项 |
| credibility | `{ grade: A/B/C/D, basis: 评级依据 }` |
| source | `{ platform, author, date, url }`，url 为原视频链接 |
| rawSummary | AI 整理的原文摘要 |
| createdAt | 发布日期 |

## 可信度分级

- A 权威：符合 WHO、国家卫健委、儿保指南口径
- B 可信：主流儿科医生共识，无明显错误
- C 参考：博主个人经验，无明确依据，仅供参考
- D 存疑：与权威口径冲突或有风险，不发布或标记辟谣

## 家人身份

每位家人用带身份标记的专属链接打开，如 `/kb/?u=mama`，手机记住后免登录。成员名单在 `data.json` 的 `members` 中维护。
