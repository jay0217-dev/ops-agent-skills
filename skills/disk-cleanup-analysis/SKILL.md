---
name: disk-cleanup-analysis
description: 磁盘满、找大文件、清理空间前分析时使用。
---

# 磁盘清理分析

## 触发条件
磁盘满、找大文件、清理空间前分析时使用。

## 常用命令
```bash
df -h; du -xhd1 / 2>/dev/null | sort -hr | head -20; find /var/log -type f -size +100M 2>/dev/null; docker system df
```

## 操作步骤
1. df 看哪个分区满。
2. du 逐层下钻找大目录。
3. 查大日志、旧备份、Docker 悬空镜像。
4. 只列可清理清单与预计释放量，删除前必须确认，禁止 rm -rf 未核对路径。

## 安全边界
- 只读检查优先；删除、重启、改配置、kill 进程前必须得到用户确认。
- 不输出密码、Token、私钥等密钥值；发现密钥只报告位置不展示内容。
- 命令中的 <占位符> 替换为实际值后再执行，不确定时先问用户。
