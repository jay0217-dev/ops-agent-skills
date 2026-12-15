---
name: k8s-pod-troubleshooting
description: Pod Pending/CrashLoopBackOff/ImagePullBackOff 排障时使用。
---

# K8s Pod排障

## 触发条件
Pod Pending/CrashLoopBackOff/ImagePullBackOff 排障时使用。

## 常用命令
```bash
kubectl get pods -A; kubectl describe pod <pod> -n <ns>; kubectl logs <pod> -n <ns> --previous; kubectl get events -n <ns> --sort-by=.lastTimestamp
```

## 操作步骤
1. get pods 定位异常状态。
2. describe 看 Events：调度、镜像、探针、OOM。
3. logs --previous 看上次崩溃原因。
4. 核对资源 requests/limits 与节点容量。
5. 给修复建议，不擅自 delete/apply。

## 安全边界
- 只读检查优先；删除、重启、改配置、kill 进程前必须得到用户确认。
- 不输出密码、Token、私钥等密钥值；发现密钥只报告位置不展示内容。
- 命令中的 <占位符> 替换为实际值后再执行，不确定时先问用户。
