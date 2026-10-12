---
author: anyexch
pubDatetime: 2026-10-12T15:00:00+08:00
title: 用 aaPanel 自建邮件服务并接入 WP Mail SMTP：一次 587 认证失败的排障复盘
featured: false
draft: false
tags:
  - WordPress
  - SMTP
  - aaPanel
  - self-hosting
  - troubleshooting
description: 从域名解析、TLS、SMTP AUTH 到 DKIM 与 PTR，复盘一次 aaPanel Mail Server 接入 WP Mail SMTP 的完整配置，并解释为什么 587 端口已开放仍会报 Could not authenticate。
---

WordPress 站点经常需要发送注册通知、密码重置、订单提醒或联系表单邮件。直接依赖 PHP `mail()` 很难稳定追踪，因此我决定在已有 VPS 上启用 aaPanel Mail Server，再让 WP Mail SMTP 通过标准的 Submission 端口发送邮件。

服务器端的安装并不复杂，真正容易踩坑的是三个经常被混在一起的问题：端口是否可达、SMTP 是否完成加密、发出的邮件是否具备足够的身份验证。它们分别对应“能不能连接”“能不能登录”和“能不能稳定送达”，不能只看一个绿色状态就判断全部正常。

本文使用以下脱敏示例：

```text
域名：example.com
邮件主机：mail.example.com
邮件账户：admin@example.com
服务器地址：203.0.113.10
```

其中 `example.com` 和 `203.0.113.10` 都是文档示例值，不对应真实服务器。

## 最终链路

整个发送链路可以简化为：

```text
WordPress / WP Mail SMTP
        ↓ 587 + STARTTLS + SMTP AUTH
Postfix Submission
        ↓ Rspamd DKIM 签名与检查
互联网收件服务器
```

服务器同时使用 Dovecot 管理邮箱认证和收件，Redis 为反垃圾组件提供状态存储，Let's Encrypt 证书则用于保护 SMTP 与 IMAP 连接。

## 先把 DNS 基础配置完整

邮件服务器至少需要以下公开记录：

| 类型 | 名称                 | 示例值                        | 用途                           |
| ---- | -------------------- | ----------------------------- | ------------------------------ |
| A    | `mail`               | `203.0.113.10`                | 让邮件主机指向服务器           |
| MX   | `@`                  | `mail.example.com`            | 指定域名的收件服务器           |
| TXT  | `@`                  | `v=spf1 a mx ~all`            | 声明允许发信的服务器           |
| TXT  | `default._domainkey` | aaPanel 生成的 DKIM 公钥      | 验证邮件签名                   |
| TXT  | `_dmarc`             | `v=DMARC1; p=quarantine; ...` | 定义 SPF/DKIM 失败后的处理策略 |

如果 DNS 托管在 Cloudflare，`mail` 记录必须使用 **DNS only**，不能开启橙云代理。Cloudflare 的普通代理不转发 SMTP 端口。

此外还要检查 PTR，也就是反向 DNS：

```text
203.0.113.10 → mail.example.com
mail.example.com → 203.0.113.10
```

第二个方向是普通 A 记录，可以在域名 DNS 中设置；第一个方向属于 IP 地址提供商管理，通常需要在 VPS 控制台的 Reverse DNS／rDNS／PTR 页面设置，或者提交支持工单。

PTR 不会决定 WordPress 能否登录 SMTP，但会影响外部收件服务器对发信 IP 的信任程度。某些面板会用服务器本地解析结果检测 PTR，可能出现假阳性，因此最好再用公共解析器从外部验证。

## aaPanel 邮件服务端配置

在 aaPanel 中安装 Mail Server 后，我完成了以下配置：

1. 将系统主机名设置为 `mail.example.com`。
2. 添加邮件域 `example.com`，A record 填写 `mail.example.com`。
3. 创建专用于 WordPress 的邮箱账户。
4. 生成 DKIM 密钥，并把公钥加入 DNS。
5. 为 `mail.example.com` 申请可信 TLS 证书。
6. 确认 Postfix、Dovecot、Rspamd 和 Redis 均正常运行。
7. 仅开放实际需要的邮件 TCP 端口。

常见端口的角色不同：

| 端口 | 协议       | 用途                                    |
| ---- | ---------- | --------------------------------------- |
| 25   | SMTP       | 邮件服务器之间传递邮件                  |
| 465  | SMTPS      | 隐式 TLS 的客户端提交方式               |
| 587  | Submission | 推荐的客户端提交端口，通常使用 STARTTLS |
| 993  | IMAPS      | 加密读取邮箱                            |

WP Mail SMTP 应使用 587，而不是拿 25 当作普通客户端登录端口。25 主要负责服务器之间的投递，也更容易受到云服务商的出站限制。

## WP Mail SMTP 推荐配置

在 WordPress 中选择 `Other SMTP`，填写：

```text
SMTP Host: mail.example.com
Encryption: TLS
SMTP Port: 587
Authentication: On
SMTP Username: admin@example.com
SMTP Password: 独立生成的强密码
```

发件人地址最好与认证账户或已授权域名保持一致，并启用强制发件人地址，避免其他插件随意改写 From。Return Path 可以根据退信处理需求开启。

密码不应该出现在文章、截图、代码仓库或公开日志里。WordPress 数据库和备份同样需要限制访问，因为 SMTP 插件必须以某种形式保存连接凭据。

## 端口明明开放，为什么仍然无法认证

最初测试时，WP Mail SMTP 返回：

```text
SMTP Error: Could not authenticate.
```

调试日志却显示连接已经成功：

```text
Connection: opened
220 mail.example.com ESMTP Postfix
EHLO www.example.com
250-STARTTLS
```

这很容易让人误以为是密码错误，或者 aaPanel 没有开放 587。但真正关键的是插件参数：

```text
Port: 587
SMTPSecure: ""
SMTPAutoTLS: false
SMTPAuth: true
```

Postfix 的 Submission 服务启用了 `smtpd_tls_auth_only=yes`。这意味着服务器只在完成 TLS 后才公布并接受 AUTH。客户端虽然连接到了 587，也成功发送了 EHLO，但它没有执行 STARTTLS，因此响应中只有：

```text
250-STARTTLS
```

却没有：

```text
250-AUTH PLAIN LOGIN
```

WP Mail SMTP 看不到可用的认证机制，于是直接退出并报告“无法认证”。整个过程甚至还没有进入真正的用户名和密码校验。

修复方法只是把 Encryption 从 `None` 改为 `TLS`。显式选择 TLS 后，客户端流程变成：

```text
连接 587
→ EHLO
→ STARTTLS
→ 再次 EHLO
→ AUTH LOGIN
→ MAIL FROM / RCPT TO / DATA
```

修复后的服务器日志能够看到 STARTTLS、SMTP AUTH、发件人、收件人和 DATA 都执行成功，外部收件服务器返回 `250 OK`，队列随后清空。

## 一套更可靠的排障顺序

以后遇到 SMTP 发送失败，可以按下面顺序检查，而不是先反复修改密码：

1. **TCP 是否可达**：确认 587 正在监听，系统防火墙和云端防火墙都允许连接。
2. **SMTP Banner 是否正常**：连接后应该收到 `220 ... ESMTP Postfix`。
3. **EHLO 能力列表**：确认服务器返回 `250-STARTTLS`。
4. **是否真的启动 TLS**：客户端日志中应该出现 STARTTLS，而不是 EHLO 后直接 QUIT。
5. **TLS 后是否出现 AUTH**：再次 EHLO 后应看到 `250-AUTH`。
6. **认证是否成功**：服务器日志应记录正确的 SASL 用户名。
7. **邮件是否离开队列**：检查最终状态是 `sent`、`deferred` 还是 `bounced`。
8. **送达验证是否完整**：最后再检查 SPF、DKIM、DMARC、PTR 和 IP 信誉。

这个顺序能快速区分网络、加密、认证和送达率问题。PTR 或 DKIM 缺失可能导致邮件进入垃圾箱，但不会让客户端在 587 上连 STARTTLS 都无法完成；反过来，端口可达也不代表 SMTP AUTH 已经可用。

## 最后的边界

自建邮件服务器的优势是控制权完整、日志清晰，也不需要把站点通知交给额外的第三方 SMTP 服务。但完成一次成功投递并不代表以后永远稳定：证书续期、DNS 记录、出站 25、IP 信誉、黑名单、队列和磁盘空间都需要持续监控。

对于业务量较小、愿意维护服务器的站点，aaPanel Mail Server 加 WP Mail SMTP 是一套可用方案。对于高送达率、批量发送或关键交易邮件，更稳妥的选择仍然是专业事务邮件服务。无论采用哪种方案，最重要的是把“连接、认证、签名、信誉”拆开验证，而不是只盯着插件最后一行错误。
