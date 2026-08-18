---
title: "Linux 常用指令"
slug: "linux-tools"
date: 2017-08-03T09:00:00+08:00
categories: ["Linux"]
tags: ["command", "Linux"]
---

* Table of Contents
<!--# - 參考網站-->
<!--more-->
# File Related
## find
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

## rsync
  - Only sync cetern file types  
    Sometimes we need only keep directory hierarchy and only want some certain type.
```  
rsync -a --include '*/' --include '*.mp3' --exclude '*' source/ target/
```
