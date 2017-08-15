---
layout: post
title: BASH Shell Scripting
category : Linux
tags : BASH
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
