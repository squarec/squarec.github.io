---
title: "建立使用 org 格式的 GitHub with Jekyll"
slug: "org-jekyll-github"
date: 2017-02-28T09:00:00+08:00
categories: ["Blog"]
tags: ["blog", "org", "github"]
---

# 簡介
## Jekyll and github
Single static page is suitble for technology blogging
## Org Mode
Org mode is a more complcated markup language for write nots.
Jekyll預設會去轉換 Jekyllroot/posts下的.md文建檔。若放在posts內的檔案為.html，其實也是可以直接套用的。不過這裡會有點修改以符合Jekyll。 其中最重要的就是所謂的Jekyll matter。
<!--more-->

如下：
```
---
layout: post
title: 建立使用 org 格式的github with jekyll
categories: BLOG
tags: blog org github
---
```

# 環境建立
## Jekyll + github

## org-mode publish
```
;; Org Publish to Stat Blog to Jekyll config Added 26 Mar 2015
 ;; http://orgmode.org/worg/org-tutorials/org-jekyll.html
 ;; Thanks to Ian BartoN
 (setq org-publish-project-alist
       '(
         ("org-squarec"
          ;; Path to your org files.
          :base-directory "~/Documents/blog/org/"
          :base-extension "org"

          ;; Path to your Jekyll project.
          :publishing-directory "~/Documents/blog/squarec.github.io/"
          :recursive t
          ;;:publishing-function org-publish-org-to-html
          :publishing-function org-html-publish-to-html
          :with-toc nil
          :headline-levels 4
          :auto-preamble nil
          :auto-sitemap nil
          :html-extension "html"
          :table-of-contents nil
          :section-numbers t
          :html_head "<link rel=\"stylesheet\" type=\"text/css\" href=\"../assets/themes/havee/css/style.css\" />"
          :body-only t ;; Only export section between <body> </body>
          )

         ("org-static-squarec"
          :base-directory "~/Documents/blog/org/"
          :base-extension "css\\|js\\|png\\|jpg\\|gif\\|pdf\\|mp3\\|ogg\\|swf\\|php"
          :publishing-directory "~/Documents/blog/squarec.github.io/assets/"
          :recursive t
          :publishing-function org-publish-attachment)

         ("combo" :components ("org-squarec" "org-static-squarec"))
         ))
```
then use
```
org-publish-all
```
to generate .html to publishing-directory/posts
