# 发布站点公告和功能更新

## 从一个地方发布公告

在 GitHub 编辑 [公共公告文件](../site-notices/notices.json)，把新条目放进 `entries`。提交到 `main` 后等待个人主页的 Pages 部署完成。其他站点在访客下次打开或刷新页面时读取这个文件。浏览器与 CDN 缓存可能让新公告晚几分钟显示。

```json
{
  "id": "2026-12-01-scheduled-maintenance",
  "date": "2026-12-01",
  "category": "service",
  "sites": ["*"],
  "startsAt": "2026-12-01T09:00:00-08:00",
  "expiresAt": "2026-12-01T12:00:00-08:00",
  "banner": true,
  "pinned": true,
  "zh": {
    "title": "计划维护",
    "summary": "今天上午 10 点至 11 点（太平洋时间）将进行维护。"
  },
  "en": {
    "title": "Scheduled maintenance",
    "summary": "Maintenance runs from 10 to 11 a.m. Pacific time today."
  }
}
```

- `sites: ["*"]` 向所有已接入站点发布。也可以填一个或多个站点 ID，例如 `["beyond-the-sticker"]` 只发给 Beyond the Sticker。公开站点 ID 包括 `portfolio`、`finance`、`earnings-lens`、`nestwise`、`showroom`、`cv-zh`、`javascript-apps`、`calculator`、`customer-map`、`subway`、`public-status` 和 `beyond-the-sticker`。
- `banner: true` 显示页顶横幅。去掉该字段可只在「通知与更新」中展示。`pinned: true` 提高展示顺序。
- `startsAt` 和 `expiresAt` 可省略。使用带时区的 ISO 时间。到期后横幅自动隐藏，历史仍可查看。立即撤下横幅时可改为 `banner: false`，需要移除内容时再删除对应条目。
- `id` 需要唯一，由小写英文字母、数字和连字符组成。文字纠错沿用原 ID，需要重新提醒时使用新 ID。可用 `body` 添加详细说明，值为段落字符串数组。
- 公共公告文件的内容对访客可见。仅限登录用户查看的通知应写入对应私有站点的公告或更新文件，并按该站流程发布。
- 发布后打开至少一个目标站点，验证横幅、详情、关闭后的行为以及无需横幅时的更新入口。

## 每次发布新功能时留记录

功能代码和更新条目放在同一次发布。普通功能记为 `category: "feature"`，使用实际发布日期，填写中英文标题和用户能做到的事。保留历史 ID。重要通知另加横幅。

- 多数站点使用对应仓库的 `site-notices/updates.json` 或 `public/site-notices/updates.json`。各仓库的 `AGENTS.md` 写了准确路径。
- ClawBot 沿用 `src/data/announcements.js` 和仓库的 Changelog。
- Earnings Lens 的产品功能记在 `config/site-notices/updates.json`。已积累的研究覆盖记录继续使用 `config/announcements.json`。
- 旧 `/CV/` 链接跳到个人主页，使用个人主页的公告和记录。
