---
date: '2026-11-20T10:44:32+08:00'
draft: false
title: 'IP Manager'
categories: ["网络"]
tags: ["Deepseek", "Python", "Github"]
---
# 企业IP管理工具 IP Manager
##

用deepseek，采用Python语言写了一个IP管理的小工具，欢迎大家使用交流。

**简介**

这是一个极简、轻量级的企业/校园内网 IP 与 VLAN 管理工具。基于 Python (Flask) 和 SQLite 开发，无需安装复杂的数据库，开箱即用，非常适用于网络管理员、实验室管理员进行 IP 地址的登记、防冲突校验和余量统计。

![图片说明](D:\blogsource\myblog\public\images\IP2612.png)

**核心功能**

🔒 登录保护：内置密码验证机制，防止无关人员查看或篡改数据（默认密码为 admin123，可在代码中修改）。  
📌 网段与 VLAN 管理：支持自定义添加网段（CIDR 格式）、绑定 VLAN ID 及填写用途备注。  
📊 可视化统计：直观的进度条显示每个网段的 IP 使用率和剩余数量（剩余不足 10 个时自动变红预警）。  
⚡ 联动筛选：在下拉菜单中选择某个网段，下方的 IP 列表会瞬间无感刷新，只显示该网段的记录。  
🛡️ 冲突防呆校验：录入已存在的 IP 时，系统会拦截并提醒“该 IP 已被占用（显示使用者与备注）”。
录入的 IP 不在所选网段内时，系统会直接报错拒绝。  
📝 信息追溯：记录每一个 IP 的使用人/设备、物理位置备注，方便出故障时快速定位。  

项目地址：[https://github.com/keyou818/IP-manager](https://github.com/keyou818/IP-manager)