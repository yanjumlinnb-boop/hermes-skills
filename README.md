# Hermes Skills — 沈栖的技能库

个人 Hermes Agent 技能包，存放排障流程、运维脚本等可复用知识。

## 技能列表

| 技能 | 用途 |
|------|------|
| [decodo-troubleshooting](decodo-troubleshooting/SKILL.md) | sing-box + decodo ISP 代理排障全流程 |

## 用法

在 Hermes Agent 中加载技能：
```
skill_view(name="decodo-troubleshooting")
```

或定期同步到 VPS：
```bash
cd ~/.hermes/skills/decodo-troubleshooting
git pull
```
