---
name: decodo-troubleshooting
description: "Diagnose and fix sing-box + decodo ISP proxy connectivity issues — SOCKS5 auth failures, flapping upstreams, status page checks, and emergency fallback."
version: 1.0.0
author: 沈栖
tags: [devops, network, proxy, sing-box, decodo]
---

# Decodo / Sing-Box 排障流程

当严哥说「网络连不上了」时，按此流程操作。

## 触发条件

- 用户反馈网络不可用
- sing-box health cron 报警
- VPS 上 `curl` 外网正常但用户设备无法通过代理访问

---

## Phase 1: 快速定位（30秒）

### 1.1 sing-box 进程状态

```bash
systemctl is-active sing-box
systemctl status sing-box | head -5
```

### 1.2 错误分类

```bash
# 看最近 5 分钟的错误
journalctl -u sing-box --since "5 min ago" --no-pager | grep -E "incorrect user|connection refused|timeout|flow mismatch" | tail -20
```

**错误类型判断**：
- `socks5: incorrect user name or password` → Phase 2（decodo 上游认证问题）
- `connection refused` / `timeout` → 上游不可达，检查端口监听
- `flow mismatch: expected xtls-rprx-vision` → 客户端 VLESS 配置问题，不是上游
- 无错误但用户连不上 → 客户端问题或 DNS

### 1.3 一日错误趋势

```bash
journalctl -u sing-box --since "today" --no-pager | grep -c "incorrect user"
```

> 日错误 > 500 说明 decodo 大规模拒绝连接

---

## Phase 2: decodo 上游诊断（2分钟）

### 2.1 直连测试三个上游

```bash
for port in 10001 10002 10003; do
    result=$(curl --socks5 "user-spj8u9q3fu:tq9ee0jNk~p29KhwFL@isp.decodo.com:$port" \
        -s -o /dev/null -w "%{http_code}" --max-time 8 https://httpbin.org/ip 2>&1)
    echo "isp.decodo.com:$port → $result"
done
```

**返回值解读**：
- `200` → 上游正常，问题在 sing-box
- `000` → 上游不可达/超时
- 混合（200/000 交替）→ decodo flapping

### 2.2 连续波动测试

```bash
for i in $(seq 1 10); do
    result=$(curl --socks5 "user-spj8u9q3fu:tq9ee0jNk~p29KhwFL@isp.decodo.com:10001" \
        -s -o /dev/null -w "%{http_code}" --max-time 5 https://httpbin.org/ip 2>&1)
    echo "#$i → $result"
done
```

> 成功率 < 50% → decodo 严重不稳定

### 2.3 检查 decodo 官方状态

浏览器访问 https://status.decodo.com 查看：
- ISP Proxies 状态（Operational / Partial outage / Major outage）
- Recent Notices 中是否有新的故障公告
- 印度 ISP 代理从 2026-06-08 起长期 partial outage

---

## Phase 3: 修复

### 3.1 重启 sing-box（首选）

```bash
systemctl restart sing-box
sleep 3
systemctl is-active sing-box
```

> 重启后观察 30 秒日志，确认 SOCKS5 错误消失

### 3.2 端口检查

```bash
# VLESS TCP
for port in 20443 20444 20447 20449; do
    ss -tlnp | grep -q ":$port " && echo "✅ :$port" || echo "❌ :$port"
done

# HY2 UDP
for port in 20445 20446 20448 20450; do
    ss -ulnp | grep -q ":$port " && echo "✅ :$port" || echo "❌ :$port"
done
```

### 3.3 紧急逃生：切 JP 直连

如果 decodo 长时间不可用，告诉用户切换到直连端口：

| 协议 | IP | 端口 | 路由 |
|------|-----|------|------|
| VLESS | VPS IP | **20449** | direct（直连） |
| HY2 | VPS IP | **20450** | direct（直连） |

> JP 端口不经过 decodo，decodo 完全挂掉也能用

---

## Phase 4: 汇报用户

简洁汇报格式：

```
1. 什么症状（SOCKS5 认证失败 / 上游不可达 / flapping）
2. decodo 官方状态（正常 / partial outage）
3. 修复结果（重启解决 / 需切换 JP）
4. 建议（等恢复 / 切端口）
```

---

## 关键文件

| 文件 | 用途 |
|------|------|
| `/etc/sing-box/config.json` | sing-box 配置 |
| `/root/.hermes/scripts/singbox-health.sh` | 健康监测脚本 |
| `/tmp/dc_key` | decodo API token（如果存了） |

## 已知坑

- sing-box 重启前可能缓存旧 SOCKS5 认证状态，即使密码正确也会反复报 `incorrect user`
- decodo ISP 代理印度区从 2026-06-08 起长期不稳定
- `~` 波浪号在密码中可能触发某些 SOCKS5 实现的解析 bug
- curl 直连测试成功 ≠ sing-box 能通（可能是认证缓存问题）
