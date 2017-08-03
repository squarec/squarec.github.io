---
layout: post
title: Linux 常用指令
category : Linux
tags : command
---

# 0. 參考網站
<!--more-->

## - find
  - 依照修改時間搜尋
```
    -mtime 搜尋檔案的修改時間(天)
    -mmin 搜尋檔案的修改時間(分鐘)
    -ctime 搜尋檔案的建立時間(天)
    -cmin 搜尋檔案的建立時間(分鐘)
    -atime 搜尋檔案的最後開啟時間(天)
    -amin 搜尋檔案的最後開啟時間(分鐘)
  ```
  Ex
  ```  
    find ./ -mtime 5  # find file modified 5 days ago
    find ./ -mtime +5 # find file modified 5 days before
    find ./ -mtime -5 # find file modified in 5 days
  ```
