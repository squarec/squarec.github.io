---
layout : post
title : LVM
category : HomeLab
tags : LVM
---
* LVM concept
  [![LVM concept][1]{:height="60%" width="60%"}][2]

  [1]: /assets/lvm.png
  [2]: https://en.wikipedia.org/wiki/Logical_Volume_Manager_(Linux)#/media/File:Lvm.svg

  LVM hierarchy is:
  PV(one or more) -> VG -> LV -> filesystem

* LVM resize practice
  1. lvm Information
     ```
     lvdisplay, vgdisplay, pvdisplay
     ```
  2. first of first : resize filesystem
     ```
     resizefs /path/<vg>/<lv>
     ```
  3. resize lv
     Since filesystem on LV is resized, then resize LV.
     ```
     lvreduce
     ```
  4. inactive vg
     ```
     vgchange -a n <vg_name>
     ````
  5. resize pv
     resize partition (/dev/sdXX) for PV
     ```
     pvresize
     ```
  6. fdisk
     Note that fdisk here is used to adjust partition table,
     make sure the start cyincs of partition is correct.
  7. force system to re-read partition table
     ```
     partprobe
     ```
