# ThoughtLite

ThoughtLite is a Typecho theme ported and extended from [ThoughtLite for Astro](https://github.com/tuyuritio/astro-theme-thought-lite). The repository name may remain `typecho-theme-thought-lite`; install the theme directory as `thoughtlite`.

## Install

1. Copy the theme files into `usr/themes/thoughtlite/`.
2. In the Typecho dashboard, open **Appearance** and activate **ThoughtLite**.
3. Open the theme settings to configure the homepage introduction, social links, and display options.

## Permalinks and pages

Set the Typecho page permalink rule to `/{slug}` and the category permalink rule to `/categories/{slug}/`.

Create independent pages with these slugs. The matching theme templates are applied automatically.

| Page slug | Purpose |
| --- | --- |
| `posts` | Post list. Create a category with slug `posts` and assign posts to it. |
| `notes` | Notes list. Create a category with slug `notes` and assign notes to it. |
| `memos` | Memories page |
| `about` | About page |
| `links` | Friend links page. Requires the Vue3Admin plugin for link management. |

## Features

- Responsive layout with light and dark themes.
- Configurable homepage introduction and social links.
- Dedicated post, notes, memories, about, and friend links pages.
- Article metadata, comments, and theme customization options.

## Credits and license

ThoughtLite is based on the work of tuyuritio and contributors to [astro-theme-thought-lite](https://github.com/tuyuritio/astro-theme-thought-lite). Upstream copyrights remain with their respective holders. The Typecho port and its additions are by HansJack. This project is licensed under GPL-3.0. See [LICENSE](LICENSE).
