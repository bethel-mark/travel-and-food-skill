# 🧳🍜 Travel & Food · 合并 Skill

> 旅游 + 美食**一本通**：给一个城市，输出「景点 + 必吃」**双重可发内容方案**。
> 等于 `travel-social-content` + `food-social-content` 的合并版，但**一次调用**搞定。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Travel Skill](https://img.shields.io/badge/Built%20on-travel--social--content-blue)](https://github.com/bethel-mark/travel-social-content)
[![Food Skill](https://img.shields.io/badge/Built%20on-food--social--content-orange)](https://github.com/bethel-mark/food-social-content)

---

## ✨ 是什么

旅游 + 美食 Skill 的合并版。**共用 references 和 examples**，通过 SKILL.md 头部关键词路由：

```
输入       ──>  关键词路由      ──>  处理模块
"北京"        [无关键词]    -->    COMBO（旅游 + 美食）
"北京景点"   [含"景点"]    -->    TOURISM
"北京美食"   [含"美食"]    -->    FOOD  
"北京 3 天"  [含天数]     -->    COMBO
```

每条路由用对应的 7 步流程，**最终输出有 3 类**：

| 模式 | 输出章节 |
|---|---|
| TOURISM | 5 子景点 + 5 风格 + 20 prompt（与 travel 相同）|
| FOOD | 5 探店点 + 5 风格 + 20 prompt（与 food 相同）|
| COMBO | 上面 2 类的并集 + Day-by-Day 行程 + 合并预算 |

---

## 🚀 快速上手

```text
用 travel-and-food-skill 为「宜宾」出 3 天 2 夜完整攻略（旅游 + 美食）。
```

或：
```text
用 travel-and-food-skill 为「成都会」出 5 大景点（不需要美食）。
```

---

## 📚 文档

| 文档 | 何时读 |
|---|---|
| [SKILL.md](SKILL.md) | 上手前必读 |
| [references/places-and-cuisines.md](references/places-and-cuisines.md) | 城市速查 |
| [examples/yibin-combined-output.md](examples/yibin-combined-output.md) | COMBO 模式样例 |

---

## 🆚 与独立 skill 的对比

| 维度 | travel | food | travel-and-food |
|---|---|---|---|
| 单一主题 | ✅ | ✅ | ❌（双主题）|
| 智能路由 | ❌ | ❌ | ✅ |
| 输出 | 5 景点 | 5 餐厅 | 5+5 + 行程 |
| 复用 references | 7 个 | 7 个 | **全部 7 个（去重）** |
| 适用 | 纯旅游用户 | 纯美食用户 | 自由行用户 |

---

## 📜 License

MIT · 与 [travel-social-content](https://github.com/bethel-mark/travel-social-content) / [food-social-content](https://github.com/bethel-mark/food-social-content) 同步。
