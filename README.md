# squarec.github.io

SF 的部落格原始碼。[Hugo](https://gohugo.io/) + [hugo-theme-diary](https://github.com/AmazingRise/hugo-theme-diary)，
push 到 `main` 後由 GitHub Actions 自動建置並發佈到 GitHub Pages。

## 目錄結構

```
hugo.toml                 站台設定（標題、選單、permalink、留言…）
content/posts/            文章，每篇一個 .md
content/posts/_index.md   /posts/ 封存頁（並轉址舊的 /archives/、/archive/）
content/about.md          About 頁
content/categories/_index.md, content/tags/_index.md
                          taxonomy 首頁（並轉址舊的 /category/、/tag/）
static/                   直接複製到站台根目錄（favicon.ico 等）
layouts/index.rss.xml     覆寫主題的 RSS 樣板，見下方「已知地雷」
archetypes/default.md     `hugo new` 的文章樣板
themes/diary/             主題（git submodule）
```

## 本機預覽

```bash
git clone --recurse-submodules git@github.com:squarec/squarec.github.io.git
cd squarec.github.io
hugo server -D          # http://localhost:1313
```

需要 Hugo **extended**（主題用 SCSS）。CI 使用的版本寫在 `.github/workflows/hugo.yml` 的 `HUGO_VERSION`。

## 寫新文章

```bash
hugo new posts/my-new-post.md
```

```yaml
---
title: "文章標題"
slug: "my-new-post"        # 決定網址，省略的話會用檔名
date: 2026-08-20T10:00:00+08:00
categories: "Linux"        # 單一字串，不要用陣列（見下方地雷）
tags: ["bash", "cli"]
---

摘要文字。

<!--more-->

內文…
```

- 網址規則 `/:year/:month/:day/:slug/`，與 Jekyll 時期一致，例如 `/2026/08/20/my-new-post/`
- `<!--more-->` 以上的內容是首頁摘要
- 圖片放 `static/`，文章中用絕對路徑引用，例如 `/assets/xxx.png`

## 已知地雷

這幾個是踩過才知道的，改設定前先看一眼：

1. **`categories` 只能是單一字串。** 主題的 `single.html` 對 `.Params.categories` 直接做 `urlize`，
   給陣列會在 build 階段炸掉（`unable to cast []string`）。`tags` 用陣列沒問題。
2. **`layouts/index.rss.xml` 是刻意覆寫的。** 主題原始版本用 `.Site.Author` 與 `.Site.LanguageCode`，
   兩者在 Hugo v0.158 已移除，不覆寫就無法 build。更新主題後如果 RSS 壞掉，先看這支。
3. **`disablePathToLower = true` 不能拿掉。** Hugo 預設把路徑轉小寫，會讓
   `/2017/07/26/TD-trascation/` 變成 404。
4. **驗證網址請比對 `public/sitemap.xml` 裡的字串**，不要用「檔案存不存在」判斷 ——
   Windows 檔案系統不分大小寫，大小寫錯了也會驗過。

## 留言

`layouts/partials/comment.html`（主題提供）支援 giscus / Disqus / utterances 等。
目前 giscus 尚未啟用，設定步驟寫在 `hugo.toml` 的 `[params]` 註解裡，填完 `data_repo_id`
與 `data_category_id` 後把 `enableGiscus` 改成 `true` 即可。

## 部署

`.github/workflows/hugo.yml` 執行 `hugo --gc --minify` 並用 `actions/deploy-pages` 發佈。
Repo 的 **Settings → Pages → Source** 需設為 **GitHub Actions**。

## 更新主題

```bash
git submodule update --remote --merge themes/diary
```

## 歷史

- 2026-08 由 Jekyll 遷移至 Hugo（先用 PaperMod，之後換成 diary），所有文章網址維持不變。
- 2017 年的 Jekyll 原始歷史保存在 `main-2017-archive` 分支。
