---
name: mysql-slow-query-analysis
description: MySQL 慢、慢查询、锁等待分析时使用。
---

# MySQL慢查询分析

## 触发条件
MySQL 慢、慢查询、锁等待分析时使用。

## 常用命令
```bash
SHOW VARIABLES LIKE 'slow_query_log%'; SHOW FULL PROCESSLIST; SELECT * FROM performance_schema.events_statements_summary_by_digest ORDER BY SUM_TIMER_WAIT DESC LIMIT 10;
```

## 操作步骤
1. 确认慢查询日志是否开启与阈值。
2. PROCESSLIST 看当前长查询与锁等待。
3. performance_schema 按总耗时找 Top SQL。
4. 对 Top SQL 做 EXPLAIN 看索引。
5. 给优化建议，不擅自 kill/加索引。

## 安全边界
- 只读检查优先；删除、重启、改配置、kill 进程前必须得到用户确认。
- 不输出密码、Token、私钥等密钥值；发现密钥只报告位置不展示内容。
- 命令中的 <占位符> 替换为实际值后再执行，不确定时先问用户。
