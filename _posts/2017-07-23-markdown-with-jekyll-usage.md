---
layout: post
title: Markdown Syntax with Jekyll
category : Jekyll
tagline: "Supporting tagline"
tags : Jekyll Markdown
---
# Markdown語法整理 (搭配Jekyll)
<!--more-->
## Link
- Link to post (relative to **posted post**)
    {% raw %}
    ```
    [REITS]({{ site.baseurl }}{% post_url 2017-08-02-reits %})
    ```
    {% endraw %}

    ex:
    {% raw %}
    ```
    [Link to a post (url)]({{ site.baseurl }}{% link _posts/2017-05-26-lvm.md %})
    ```
    {% endraw %}

    [Link to a post url ]({{ site.baseurl }}{% link _posts/2017-05-26-lvm.md %})

- Link to documents (relative to **file inside dir**)
    {% raw %}
    ```
    [Link to a document]({{ site.baseurl }}{% link _collection/name-of-document.md %})
    [Link to a post]({{ site.baseurl }}{% link _posts/2016-07-26-name-of-post.md %})
    [Link to a page]({{ site.baseurl }}{% link news/index.html %})
    [Link to a file]({{ site.baseurl }}{% link /assets/files/doc.pdf %})
    ```
    {% endraw %}
  ex:
  {% raw %}
  ```
  [Link to .md post in _posts]({{ site.baseurl }}{% link _posts/2017-05-26-lvm.md %})
  ```
  {% endraw %}
  [Link to a post in _posts]({{ site.baseurl }}{% link _posts/2017-05-26-lvm.md %})

## Drafts
This is an example of a draft. Read more here: [http://jekyllrb.com/docs/drafts/](http://jekyllrb.com/docs/drafts/)
