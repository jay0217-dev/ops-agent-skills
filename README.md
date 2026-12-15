# Ops Agent Skills 运维 Agent 技能包（免费版 v1.0）

给 AI Agent（Muse / Claude Code / Codex 等支持 SKILL.md 的工具）装的运维技能：巡检、排障、检查、复盘，命令真实可用，只读优先、危险操作先确认。

**English:** A free pack of 10 ops skills for AI agents — server inspection, log troubleshooting, Docker/K8s checks, certificate expiry, disk analysis, Nginx, MySQL slow queries, backup verification, and alert review. Read-only first; destructive actions require confirmation.

## 安装方法
把 `skills/` 下需要的技能目录复制到你的 Agent 技能目录即可，例如：
```bash
cp -r skills/server-inspection ~/workspace/custom-skills/
# 或整包复制
cp -r skills/* <你的技能目录>/
```
重启/刷新 Agent 后，用自然语言触发，如「巡检一下服务器」「Pod 一直 CrashLoop 帮我排障」。

## 技能清单
| 技能 | 用途 |
|---|---|
| server-inspection | 服务器巡检：用户要求巡检服务器、查负载/内存/磁盘/进程健康时使用。 |
| log-troubleshooting | 日志排障：服务报错、查日志、定位故障时间线时使用。 |
| docker-deployment-check | Docker部署检查：检查容器部署、容器起不来、镜像/卷/网络问题时使用。 |
| k8s-pod-troubleshooting | K8s Pod排障：Pod Pending/CrashLoopBackOff/ImagePullBackOff 排障时使用。 |
| cert-expiry-check | 证书到期检查：检查 TLS 证书到期、域名证书巡检时使用。 |
| disk-cleanup-analysis | 磁盘清理分析：磁盘满、找大文件、清理空间前分析时使用。 |
| nginx-config-check | Nginx配置检查：Nginx 502/配置错误/重载前检查时使用。 |
| mysql-slow-query-analysis | MySQL慢查询分析：MySQL 慢、慢查询、锁等待分析时使用。 |
| backup-verification | 备份验证：验证备份是否可用、恢复演练检查时使用。 |
| alert-review | 监控告警复盘：告警复盘、误报分析、值班交接时使用。 |

## Pro 版预告（订阅占位）
Pro 版计划包含：自动巡检报告生成、K8s 集群健康评分、多机批量巡检、告警根因关联、备份自动演练等。订阅入口即将开放（占位，敬请期待）。

## 安全说明
所有技能默认只读；删除、重启、改配置前必须经用户确认；不展示密钥内容。

## License
MIT
