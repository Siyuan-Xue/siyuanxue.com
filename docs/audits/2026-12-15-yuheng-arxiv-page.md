# 2026-12-15 语衡条目改为 arXiv 论文页

用户要求：把语衡研究条目现在指向的 ACM 页面换成 arXiv 论文页，规范地址为 `https://arxiv.org/abs/2612.20836`。直接提交并推送 `main`，由现有 Deploy production 发布两站。

开工时 `main` 为 `64b5c6e`（PR #6 的合并提交），工作区干净。`src/data/site.ts` 的语衡 `href` 与双语图集 `links` 都是 `https://dl.acm.org/doi/10.1145/3862739.3863206`。图集仍是 `draft: false`、`preview: true` 的占位预览。

本次只替换这条公开页链接。图集标题、介绍、角色、占位图、`preview`、`noindex` 和 sitemap 排除都不改。ACM 地址不再保留。

## 修改

- `src/data/site.ts`：语衡 `href` 改为上述 arXiv 地址，`external` 保持 `true`。标题、NLPCC 与年份保留。
- 双语 `links` 各用同一 URL 替换原来的 ACM 项。英文标签 `arXiv paper`，中文标签 `arXiv 论文`。
- 首页研究条目因此指向 arXiv 论文页，新标签打开；`/gallery/yuheng/` 仍生成，保持 `noindex`，不进 sitemap。正式图集的首页仍进站内图集。

## 联动清单

| 项目 | 状态 |
|---|---|
| 双语图集 `links`、首页研究条目、`site.ts` 来源地址 | 已更新 |
| 写死 ACM 地址的产物测试与图集指南 | 已更新 |
| 图集正文、角色、占位图、`preview`、sitemap | 不适用；占位图集仍不索引 |
| 媒体、身份资料、域名、CI、Nginx | 不适用 |
| 2026-12-13 ACM 审计 | 保留为当时记录，不改写 |
| 生产发布 | 已上线。[Actions 49505093187](https://github.com/Siyuan-Xue/siyuanxue.com/actions/runs/49505093187) 成功发布 `c2bc40e5cfd97dcb670ccbfe35e668311effc423`（verify、deploy、IndexNow 成功，rollback skipped）。两域名 `/__health` 均为该 SHA |

## 本次验证

- `bun run check`：0 errors / 0 warnings / 0 hints。
- `bun run test`：229 pass / 0 fail。
- `bun run build`（含 `test:output`）：双语构建成功；51 pass / 0 fail，8288 次断言。英文首页研究条目为 `Yuheng · multimodal metaphor detection`，中文为 `语衡 · 多模态隐喻检测`，`href` 均为 `https://arxiv.org/abs/2612.20836`，`target="_blank"`，`rel="noopener noreferrer"`。两语言图集相关资料各有一条对应标签的同一链接。产物中不再出现 ACM 地址。
- `bun run test:gallery`：1 pass / 0 fail，352 次断言。

## 线上验收

2026-12-15 公网读取，两域名 `/__health` 均为 `c2bc40e5cfd97dcb670ccbfe35e668311effc423`。

- `https://siyuanxue.com/`：研究条目为 `<a href="https://arxiv.org/abs/2612.20836" class="bullet-list_link" target="_blank" rel="noopener noreferrer">Yuheng · multimodal metaphor detection</a>`。ACM 地址出现 0 次。
- `https://xuesiyuan.com/`：同一 `href` 与 `target="_blank"`，文字为 `语衡 · 多模态隐喻检测`。ACM 地址出现 0 次。
- `https://siyuanxue.com/gallery/yuheng/`：资料链接为 `arXiv paper`，指向同一 arXiv 地址。ACM 地址出现 0 次。
- `https://xuesiyuan.com/gallery/yuheng/`：资料链接为 `arXiv 论文`，指向同一 arXiv 地址。ACM 地址出现 0 次。

## 恢复

把 `site.ts` 的语衡 `href` 和双语 `links` 改回 `https://dl.acm.org/doi/10.1145/3862739.3863206`，标签改回 `ACM public page` / `ACM 公开页面`。紧急回退用 Actions rollback 到推送前仍保留的成功 release。
