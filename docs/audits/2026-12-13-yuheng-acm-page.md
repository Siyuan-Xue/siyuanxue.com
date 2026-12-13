# 2026-12-13 语衡条目加入 ACM 公开页

用户要求：把新公开的 ACM 页面 `https://dl.acm.org/doi/10.1145/3862739.3863206` 加到个人网站研究栏目的语衡条目，并让这个链接可用。

开工时 `main` 为 `bc26a68`，工作区干净。语衡在 `src/data/site.ts` 的 `href` 仍是 `/wip/`，双语图集 `src/content/galleries/yuheng/{en,zh}.json` 为 `draft: false`、`preview: true`，`links` 为空。首页因此指向占位图集 `/gallery/yuheng/`，不显示「整理中」。

Crossref 对该 DOI 的记录是 2026-12-13 在线发表的会议论文，作者名单包含 Siyuan Xue（北京邮电大学）。本次只加公开页链接，不改图集标题、介绍、角色或占位图。

## 修改

- `src/data/site.ts`：语衡 `href` 改为上述 ACM 地址，`external` 改为 `true`。标题、NLPCC 与年份保留。
- `src/utils/gallery.ts`：占位预览（`preview: true`）若来源已有 `external: true` 的 http(s) 公开页，首页用该地址，新标签打开，沿用图集标题和 `homeMeta`，不再指向占位图集，也不重复列出图集。正式图集仍以 `/gallery/<slug>/` 为首页链接。没有公开页的占位预览仍进入首页图集。
- 双语 `links` 各增加一条同一 URL。英文标签 `ACM public page`，中文标签 `ACM 公开页面`，沿用图集「相关资料」列表。
- 首页研究条目因此指向 ACM 公开页；`/gallery/yuheng/` 仍生成，保持 `noindex`，不进 sitemap。

## 联动清单

| 项目 | 状态 |
|---|---|
| 双语图集 `links`、首页研究条目、`site.ts` 来源地址 | 已更新 |
| 图集正文、角色、占位图、`preview`、sitemap | 不适用；占位图集仍不索引 |
| 媒体、身份资料、域名、CI、Nginx | 不适用 |
| 图集指南与本审计 | 已更新 |
| 生产发布 | 待处理；合并到 `main` 后由现有 Actions 发布，本分支不直接推 `main` |

## 本次验证

- `bun run check`：0 errors / 0 warnings / 0 hints。
- `bun run test`：229 pass / 0 fail。
- `bun run build`（含 `test:output`）：双语构建成功；51 pass / 0 fail，8288 次断言。英文首页研究条目为 `Yuheng · multimodal metaphor detection`，中文为 `语衡 · 多模态隐喻检测`，`href` 均为该 ACM 地址，`target="_blank"`，`rel="noopener noreferrer"`，无「整理中」或年份括号。两语言图集相关资料各有一条对应标签的同一链接。
- `bun run test:gallery`：1 pass / 0 fail，352 次断言。

## 恢复

把 `site.ts` 的语衡 `href` 改回 `/wip/`、`external` 改回 `false`，并删掉双语 `links` 中的 ACM 项；`galleryHomeItems` 的占位预览例外可一并还原。正式图集的首页行为不依赖这次例外。紧急回退用 Actions rollback 到合并前仍保留的成功 release。
