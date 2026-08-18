---
title: "BASH Shell Scripting"
slug: "bash-shell-scripting"
date: 2017-08-14T09:00:00+08:00
categories: ["Linux"]
tags: ["Bash"]
---

# 1. getopts用法
```
while getopts “a:b:c:?” argv
do
     case $argv in
         a)
             VAR1=$OPTARG
             ;;
         b)
             VAR2=$OPTARG
             ;;
         c)
             VAR3=$OPTARG
             ;;
         ?)
             usage
             exit
             ;;
     esac
done
```
