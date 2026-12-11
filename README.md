# AI Skills

用于存放和管理个人 AI Agent Skills 的仓库。

## 已有 Skills

| Skill 名称 | 说明 | 路径 |
| --- | --- | --- |
| `antigravity-global-chinese-setup` | 配置 Antigravity 全局中文回复规则（中文原生协议 v5.0）及标准规则/技能目录速查 | [SKILL.md](skills/antigravity-global-chinese-setup/SKILL.md) |
| `openwrt-mu5250-flash` | 中兴 U60 Pro（MU5250）OpenWrt 25.12.6 云端编译、SSH 预检、离线刷入、验收与无损卸载指南 | [SKILL.md](skills/openwrt-mu5250-flash/SKILL.md) |
| `zte-u60pro-persistent-ssh` | 通过 USB ADB 为中兴 U60 Pro（MU5250）5G 随身路由器部署、验证及恢复持久化 Dropbear SSH 服务 | [SKILL.md](skills/zte-u60pro-persistent-ssh/SKILL.md) |

## 目录结构

```text
ai-skills/
├── README.md
└── skills/
    └── <skill-name>/
        ├── SKILL.md          # Skill 核心说明与指令（必需）
        ├── scripts/          # 辅助脚本（可选）
        └── references/       # 参考文档或模板（可选）
```

## Skill 编写规范

每个 Skill 放在 `skills/<skill-name>/` 目录下，至少包含一个 `SKILL.md` 文件，顶部使用 YAML Frontmatter 声明名称和触发描述：

```markdown
---
name: my-skill
description: 简明描述这个 Skill 的功能以及何时应该触发使用它。
---

# My Skill

具体的执行步骤、注意事项和示例。
```

## 使用方式

- 将某个 Skill 目录复制到本地 Agent 的 skills 目录（例如 `~/.gemini/config/skills/` 或项目 `.agent/skills/`）即可使用。
