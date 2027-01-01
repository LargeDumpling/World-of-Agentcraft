# World-of-Agentcraft

一个收录可复用 Agent.md 角色定义的仓库。

这里定义的是角色本身：负责什么、怎么工作、哪些不做、产出什么样。文件里不写机器路径、代理地址、汇报位置或任何敏感信息，因此可以被复制、复用、重复例化。

## 仓库内容

| 路径 | 说明 |
|---|---|
| `_template.md` | 新角色的起点模板 |
| `titans/aman-thul.md` | Aman'Thul 的角色定义 |
| `.gitattributes` | 行尾统一为 LF |

## 新建一个角色

1. 复制 `_template.md` 为新的角色文件；
2. 填写「定位、工作方式、边界（Never）、输出规范」四段。

## 在 Orca 中使用

Orca 只会自动注入 Bot 的 `SOUL.md`，不会加载本仓库的文件，所以要在 `SOUL.md` 里写一行入口：

```markdown
## How I work

- 角色定义以 `<角色文件在本仓库中的路径>` 为准，每次开始先读它；本文件只放入口与实例配置。
- <实例配置：本地仓库路径、git 代理、汇报位置、临时调整等>
```

机器路径、代理、汇报位置、临时调整写进 `SOUL.md`；敏感信息（密钥、凭证）不进本仓库，也建议不进 `SOUL.md`，交给系统 keyring 之类的机制。

## 划分标准

**换个实例是否仍然成立**：换个 Bot、换台机器、换个仓库仍然成立的，写进角色定义文件；只对当前实例成立或敏感的，留在本实例的 `SOUL.md`。临时调整经证实长期有效后，迁入角色定义。

---

A fan-made, non-commercial homage to World of Warcraft, for organizing Agent.md files.
