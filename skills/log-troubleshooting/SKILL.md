---
name: log-troubleshooting
description: 服务报错、查日志、定位故障时间线时使用。
---

# 日志排障

## 触发条件
服务报错、查日志、定位故障时间线时使用。

## 常用命令
```bash
journalctl -u <service> --since '1 hour ago' --no-pager | tail -200; grep -iE 'error|fail|panic|timeout' <logfile> | tail -100
```

## 操作步骤
1. 确认服务名与故障时间窗。
2. journalctl 或日志文件按时间窗截取。
3. grep 关键词并去重计数。
4. 按时间线梳理首个异常与连锁反应。
5. 给出根因假设与验证命令，不直接改配置。

## 安全边界
- 只读检查优先；删除、重启、改配置、kill 进程前必须得到用户确认。
- 不输出密码、Token、私钥等密钥值；发现密钥只报告位置不展示内容。
- 命令中的 <占位符> 替换为实际值后再执行，不确定时先问用户。
