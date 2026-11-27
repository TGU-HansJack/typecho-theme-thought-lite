# ThoughtLite

ThoughtLite 是基于 [ThoughtLite for Astro](https://github.com/tuyuritio/astro-theme-thought-lite) 移植并扩展的 Typecho 主题。仓库目录可以继续叫 `typecho-theme-thought-lite`，安装到 Typecho 时请使用主题目录名 `thoughtlite`。

## 安装

1. 将主题文件放入 Typecho 的 `usr/themes/thoughtlite/`。
2. 在 Typecho 后台进入「控制台 → 外观」，启用 **ThoughtLite**。
3. 进入主题设置，配置首页介绍、社交链接和显示选项。

## 固定链接与页面

Typecho 页面链接规则设置为 `/{slug}`，分类链接规则设置为 `/categories/{slug}/`。

创建以下 slug 的独立页面，主题会自动使用对应模板。

| 页面 slug | 用途 |
| --- | --- |
| `posts` | 博文列表。请同时创建 slug 为 `posts` 的分类，并将博文归入该分类。 |
| `notes` | 手记列表。请同时创建 slug 为 `notes` 的分类，并将手记归入该分类。 |
| `memos` | 回忆页 |
| `about` | 关于页 |
| `links` | 友情链接页；需要启用 Vue3Admin 插件管理友链。 |

## 功能

- 响应式布局，支持明暗主题。
- 可配置首页介绍和社交链接。
- 提供博文、手记、回忆、关于和友情链接页面。
- 支持文章信息、评论和主题外观设置。

## 来源与许可

本主题基于 tuyuritio 及贡献者的 [astro-theme-thought-lite](https://github.com/tuyuritio/astro-theme-thought-lite)。上游版权归各自权利人所有，Typecho 移植及新增内容由 HansJack 完成。本项目采用 GPL-3.0，详见 [LICENSE](LICENSE)。
