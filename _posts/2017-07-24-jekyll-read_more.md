---
layout: post
title: Jekyll read more plugin
categories: Jekyll
tags: Jekyll
---

## Jekyll 如何實現 Read More功能
### 使用 *Plugin: excerpt*

可能是因為這個功能太常用了，Jekyll 有excerpt這個plugin來實現Read more功能

在_config.yml里，指定文章Read More的分隔關鍵字，例如：
```
excerpt_separator:  "\n\n\n\n"
```
<!--more-->

### 修改index.html
加入
{% raw %}
```
    {{ post.excerpt }}
```    
{% endraw %}
一般情况下，摘要需要去掉html标签，所以一般这样用：
{% raw %}
```
{{ post.excerpt | strip_html }}
```
{% endraw %}

不過因為目前還沒碰到問題，所以先保持第一種作法即可
