---
title: "SSH密钥"
date: 2027-01-01T17:20:00+08:00
slug: "a2b0dad3"
draft: false
tags: ["ssh"]
categories: ["计算机"]
description: ""
---

## win

```shell
$alias = "vps1"
ssh-keygen -t ecdsa -b 384 -f "$env:USERPROFILE\.ssh\id_ecdsa_$alias" -C $alias
```

## linux

```shell
alias=vps1
ssh-keygen -t ecdsa -b 384 -f ~/.ssh/id_ecdsa_$alias -C "$alias"
```
