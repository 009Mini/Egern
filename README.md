<div align="center">

# Egern 自用模块

Egern 模块与脚本合集，按需添加，避免一次启用过多模块。

![Client](https://img.shields.io/badge/Client-Egern-2da44e?style=flat-square)
![Type](https://img.shields.io/badge/Type-Modules-2ea44f?style=flat-square)
![Config](https://img.shields.io/badge/Config-2026--02--27-lightgrey?style=flat-square)

[快速导入](#快速导入) · [模块导航](#模块导航) · [目录结构](#目录结构) · [使用说明](#使用说明)

</div>

> [!WARNING]
> 使用重写、脚本或 MITM 功能前，请先在 Egern 中安装并信任 CA 证书。部分模块需要手动获取 Cookie / Token，请先阅读模块内的说明。

## 快速导入

| 类型 | 目录 | 说明 |
| --- | --- | --- |
| 模块 | `Module/` | 在 Egern 的「模块」中从 URL 添加 |
| 脚本 | `Scripts/` | 模块引用的 JavaScript，一般无需单独导入 |

> 示例：[Q-Search.module raw](https://raw.githubusercontent.com/009Mini/Egern/main/Module/Q-Search.module)，把最后的文件名换成需要的模块。

### 常用模块

| 模块 | 用途 |
| --- | --- |
| `wechat.module` / `wechat.sgmodule` | 微信增强：分流、去广告、外链解锁；两个版本按需选一个 |
| `Q-Search.module` | Safari 搜索增强 |
| `sub-info.module` / `SubscribeInfo.yaml` | 订阅流量信息；两个版本按需选一个 |
| `BuyUnlock.module` | Buy 解锁 |
| `10086.module` | 移动余量查询 |
| `Amap_cookie.module` | 高德打车签到 |
| `BDYY.module` | 波点音乐增强 |
| `ChinaMobile.module` | 中国移动去广告 |
| `ChinaBroadnet_cookie.module` | 广电 Cookie |
| `tuhu.module` | 途虎签到 |
| `Wechat_pay_coupon.module` | 微信支付有优惠 |
| `Yuchen_cookie.module` | 雨晨 Cookie |
| `52pojie_cookie.module` | 吾爱破解 Cookie |
| `sfsy_token.module` | 顺丰 Token |
| `smzdm_cookie.module` | 什么值得买 Cookie |
| `Nodeseek_token.module` / `NodeSeekcookie.module` | Nodeseek Token / Cookie；按需选一个 |
| `TgExternalLink_Jump_Intent.module` / `TgExternalLink_Jump_Sg.module` | Telegram 外链跳转；按客户端选一个 |

## 模块导航

| 分类 | 内容 |
| --- | --- |
| 查询与签到 | 移动余量、高德打车、途虎、微信支付有优惠、雨晨、顺丰、什么值得买、Nodeseek |
| 去广告与增强 | 微信增强、波点音乐、中国移动、Buy 解锁、Q-Search |
| 订阅与链接 | 订阅流量、Telegram 外链跳转 |
| 小程序 | `Scripts/WexinMiniPrograms/` 下的便利店、奶茶、共享单车等小程序去广告 |

## 目录结构

```text
Egern/
├── Module/                 # 21 个模块
└── Scripts/                # 模块引用的 JavaScript
    └── WexinMiniPrograms/  # 微信小程序去广告脚本
```

## 使用说明

1. 在 Egern 中安装并信任 CA 证书。
2. 打开「模块」，添加上表需要的 `.module` 或 `.sgmodule` 链接。
3. 微信增强的两个版本不要同时启用；按需选择 `.module` 或 `.sgmodule`。
4. Nodeseek 的 Cookie / Token 模块按需选一个；订阅信息两个版本同理。
5. 模块更新后如果行为异常，先关闭最近新增的模块，再逐个排查。

## 更新记录

| 日期 | 内容 |
| --- | --- |
| 2026-12-11 | 补全 README；整理模块导航，标注重复版本；历史链接统一到 `009Mini` |

## 免责声明

本仓库资源仅供个人学习与交流使用，请勿用于商业用途或违反相关服务条款的场景。
