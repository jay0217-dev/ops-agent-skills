---
name: nginx-config-check
description: Nginx 502/配置错误/重载前检查时使用。
---

# Nginx配置检查

## 触发条件
Nginx 502/配置错误/重载前检查时使用。

## 常用命令
```bash
nginx -t; nginx -T 2>/dev/null | head -100; tail -100 /var/log/nginx/error.log; curl -I http://127.0.0.1
```

## 操作步骤
1. nginx -t 先验语法。
2. nginx -T 核对 server/upstream 实际生效配置。
3. error.log 看 upstream 连接错误。
4. curl 本地与域名对比定位层。
5. 改配置后先 -t 再 reload，不直接 restart。

## 安全边界
- 只读检查优先；删除、重启、改配置、kill 进程前必须得到用户确认。
- 不输出密码、Token、私钥等密钥值；发现密钥只报告位置不展示内容。
- 命令中的 <占位符> 替换为实际值后再执行，不确定时先问用户。
