---
name: docker-deployment-check
description: 检查容器部署、容器起不来、镜像/卷/网络问题时使用。
---

# Docker部署检查

## 触发条件
检查容器部署、容器起不来、镜像/卷/网络问题时使用。

## 常用命令
```bash
docker ps -a; docker logs --tail 200 <container>; docker inspect <container>; docker compose ps
```

## 操作步骤
1. docker ps -a 看状态与重启次数。
2. 异常容器看 logs 尾部与 exit code。
3. inspect 核对端口、卷、环境变量（不输出密钥值）。
4. compose 项目看服务依赖与健康检查。
5. 汇总问题与修复建议，重启前先征得确认。

## 安全边界
- 只读检查优先；删除、重启、改配置、kill 进程前必须得到用户确认。
- 不输出密码、Token、私钥等密钥值；发现密钥只报告位置不展示内容。
- 命令中的 <占位符> 替换为实际值后再执行，不确定时先问用户。
