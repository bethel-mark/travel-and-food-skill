# Repository Description

> 此文件专为 GitHub 仓库页提供精简的项目说明（区别于 [`SKILL.md`](SKILL.md) 的完整技能规范）。

---

## 🧳🍜 travel-and-food-skill · 一句话定位

**融合版**：给一个城市，输出一份「**景点打卡 + 必吃探店**」组合可发方案 —— 1 句话智能路由到 `tourism / food / combo / auto` 4 模式，1 份输入输出 7-15 天完整攻略。

---

## 🎯 何时使用

- 想要「XX 城市 3 天 2 夜完整攻略」(旅游+美食合并版)
- 想要一份输入输出「5 大景点 + 5 大必吃 + Day-by-Day 行程」
- 已经是 [`travel-social-content`](../travel-social-content/) 或 [`food-social-content`](../food-social-content/) 用户，想合并

---

## ✨ 核心差异化

```
输入: "宜宾 3 天 2 夜攻略"
       │
       ▼ [关键词路由]
       │
       ├─ 含「景点」/「玩」 →  tourism 模式（5 子景点）
       ├─ 含「探店」/「必吃」 →  food 模式（5 餐厅）
       └─ 含「X」/「攻略」  →  combo 模式（两份 + 行程）
```

**比起分别调用 travel + food 两个 skill**，本 skill：
- 一次 prompt 触发两套流程
- 输出含 Day-by-Day 行程表
- 输出含合并预算
- 输出含合并 prompt 套件（去重）

---

## 💡 架构亮点

| 维度 | 设计 |
|---|---|
| **references/** | 6 文件用 symlink 指向两个源仓库 |
| **examples/** | 9 个城市样例用 symlink 复用 |
| **scripts/api/** | 全部软链复用 |
| **本地安装** | 软链到 `~/.codex/skills/travel-and-food-skill` |

**单点修改 = 3 个仓库同步更新**

---

## 🚀 快速上手

```text
用 travel-and-food-skill 为「宜宾」出 3 天 2 夜完整攻略。

bash scripts/install.sh symlink
```

---

## 📦 包含内容

| 文件 | 来自 |
|---|---|
| `SKILL.md`（统一版 + 智能路由）| **本仓库独家** |
| `references/places-and-cuisines.md` | **本仓库独家**（合并版速查）|
| `references/dining-types.md` 等 6 个 | 软链自 travel / food |
| `examples/yibin-combined-output.md` | **本仓库独家**（519 行 COMBO 样例）|
| 9 个城市 examples | 软链自 travel / food |
| `scripts/install.sh` / `api/` / `docs/` | 软链 + 复用 |

---

## 🔗 关联 Skill

- [`../travel-social-content/`](../travel-social-content/) —— 旅游专属版（v1.0）
- [`../food-social-content/`](../food-social-content/) —— 美食专属版（v0.1）

3 个 skill 共计 8000+ 行内容 + 11 个城市样例 + 16 模型实战 prompt

## 📜 版本 / 合规

- License: MIT
- v1.0.0 首发
- 合并版本，与 travel + food 同步迭代

---

> 🏷 **GitHub Topics**: `claude-code` · `codex` · `skill` · `travel` · `food` · `combo` · `social-media` · `xiaohongshu` · `instagram` · `daily`
