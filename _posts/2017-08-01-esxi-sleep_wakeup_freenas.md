---
layout: post
title: FREENAS SLEEP與自動喚醒實作計畫
category : IT
tags : [ESXI FREENAS]
---
# 0. 前言
FREENAS應該是目前環境吃電的大戶。分析目前的使用狀況，其實在深夜到隔天這段期間，FREENAS基本上是處於閒置的狀態。本篇gist要嘗試做到讓FREENAS
1. Auto Sleep
2. Auto Wakeup

處理第一項感覺難度不大，頂多一個Cronjob就解決了，
問題是睡完喚醒需要誰來發動？
另外，若每天定時開關HDD, 會不會縮短HDD年限？
這都是值得觀察的地方。
