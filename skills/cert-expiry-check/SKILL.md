---
name: cert-expiry-check
description: 检查 TLS 证书到期、域名证书巡检时使用。
---

# 证书到期检查

## 触发条件
检查 TLS 证书到期、域名证书巡检时使用。

## 常用命令
```bash
echo | openssl s_client -servername <domain> -connect <domain>:443 2>/dev/null | openssl x509 -noout -dates -subject -issuer
```

## 操作步骤
1. 对每个域名跑 openssl 取 notAfter。
2. 计算剩余天数，<30 天预警、<7 天紧急。
3. 核对 SAN 是否覆盖域名。
4. 输出表格：域名/到期日/剩余天数/颁发者。

## 安全边界
- 只读检查优先；删除、重启、改配置、kill 进程前必须得到用户确认。
- 不输出密码、Token、私钥等密钥值；发现密钥只报告位置不展示内容。
- 命令中的 <占位符> 替换为实际值后再执行，不确定时先问用户。
