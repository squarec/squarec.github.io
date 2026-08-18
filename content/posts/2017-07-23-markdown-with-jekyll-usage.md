---
title: "Markdown Syntax with Jekyll"
slug: "markdown-with-jekyll-usage"
date: 2017-07-23T09:00:00+08:00
categories: ["Jekyll"]
tags: ["Jekyll", "Markdown"]
---

# Markdown語法整理 (搭配Jekyll)
<!--more-->
## Link
- Link to post (relative to **posted post**)
    ```
    [REITS](/2017/08/02/reits/)
    ```

    ex:
    ```
    [Link to a post (url)](/2017/05/26/lvm/)
    ```

    [Link to a post url ](/2017/05/26/lvm/)

- Link to documents (relative to **file inside dir**)
    ```
    [Link to a document]({% link _collection/name-of-document.md %})
    [Link to a post](/2016/07/26/name-of-post/)
    [Link to a page]({% link news/index.html %})
    [Link to a file]({% link /assets/files/doc.pdf %})
    ```
  ex:
  ```
  [Link to .md post in _posts](/2017/05/26/lvm/)
  ```
  [Link to a post in _posts](/2017/05/26/lvm/)

## Drafts
This is an example of a draft. Read more here: [http://jekyllrb.com/docs/drafts/](http://jekyllrb.com/docs/drafts/)
