---
name: travel-and-food-skill
description: >
  **支持 WebSearch 实时数据**（无联网时自动回退到 LLM 知识 + 速查档案）
  融合旅游 + 美食的社媒内容生成 Skill。当用户希望为某个城市同时产出「景点打卡 + 必吃探店」两份可发布的图文/视频内容时调用本 skill。智能判定用户的输入意图 —— 单旅游（5 个子景点）/ 单美食（5 个探店点 × 4 维度选店）/ 组合模式（先旅游后美食再合并成「3 天 2 夜」总览）。输入城市名（可附平台 + 风格 + 预算 + 场景），自动搜索爆款、提炼标签、生成 5 种风格的中英文对照文案与 AI 生图 Prompt、给出选店策略与发布建议，输出 1 份可复制粘贴的 Markdown 方案。 触发词：旅游美食、景点探店、城市打卡、travel food。 Use when 用户要求为某个城市同时产出景点打卡+美食探店。
---

# 🧳🍜 Travel & Food · 旅游 + 美食一体内容生成

> 一句话定位：**输入城市，输出一份「景点打卡 + 必吃探店」组合可发内容方案**。

本 Skill 是 [`travel-social-content`](../travel-social-content) + [`food-social-content`](../food-social-content) 的融合版本，**共用 7 步流程 + 5 风格 + 4 平台** 架构，但**根据输入关键词智能路由**：

```
输入关键词判定：
  「宜宾 3 天」「旅游路线」「景点」    →  单旅游模式（5 子景点）
  「美食」「探店」「必吃」「餐厅」       →  单美食模式（5 探店点）
  「宜宾」「成都是否好玩」「北京自由行」 →  组合模式（旅游 + 美食 + 3 天 2 夜）
```

---

## ✅ 何时调用

✅ 调用场景：
- 「给我一份 XX 城市 3 天 2 夜的完整攻略」(旅游 + 美食合并)
- 「北京 5 大景点 + 5 大必吃」
- 「成都只想要美食」/ 「重庆只想要景点」(单模式)
- 「佛山的早茶+岭南文化」(地域文化合并)

❌ 不要调用：
- 与景点+美食无关的主题（如电商、文案、代码）
- 「XX 餐厅好不好吃」(纯问答，不是内容方案)

---

## 📥 输入约定

| 字段 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `城市` | ✅ | — | 例：「宜宾」/「成都」/「北京」|
| `意图` | ❌ | `auto` | `auto / tourism / food / combo` |
| `平台` | ❌ | `小红书` | 见 platforms.md |
| `风格` | ❌ | `反差吸引型` | 见 copywriting-formulas.md |
| `预算` | ❌ | — | 美食用：人均 ¥X |
| `场景` | ❌ | — | 美食用：约会 / 商务 / 独食 |
| `天数` | ❌ | `3` | combo 模式用 |

---

## 🧭 7 步标准流程

### Step 1 · 意图路由
按用户输入关键词自动判定模式：

```
输入含「3 天」「路线」「景点」「玩」       →  TOURISM
输入含「探店」「餐厅」「必吃」「美食」     →  FOOD
输入含「X」「好玩」「自由行」「攻略」      →  COMBO（默认）
未匹配上：COMBO
```

### Step 2 · 搜索信息（**联网 + 自动回退**）

Skill 支持两种运行模式，**优先尝试联网，失败自动回退**：

#### 🌐 模式 A：联网模式（WebSearch / WebFetch）

当 Agent 支持 `WebSearch` / `WebFetch` 工具时调用：

| 信息类型 | 推荐工具 | 搜索词模板 |
|---|---|---|
| 景点/餐厅基础信息 | WebSearch | `{目的地} 简介 {当前年}` |
| 门票 / 开放时间 / 价格 | WebSearch | `{地点} 门票 开放时间 {当前年}` |
| 爆款规律 | WebSearch | `{目的地} 小红书 爆款 {当前年}` |
| 实时热门 | WebSearch | `{目的地} 热门话题 {当前月}` |
| 实测信息 | WebFetch | 携程/小红书/抖音 URL |

#### 📴 模式 B：离线模式（LLM 内建知识 + 速查档案）

当 Agent **无 WebSearch 工具** 或 **联网失败**时自动回退：

1. **首选**：本 skill 的速查档案（destinations.md）
2. **兜底**：宿主 LLM 的预训练知识
3. **补充**：用户提供的参考资料

#### ⚙️ 回退触发条件

```
❌ 触发回退的条件（任一即触发）：
  • Agent 工具列表中无 WebSearch / WebFetch
  • WebSearch 调用返回 timeout / 403 / network error
  • WebSearch 返回空结果
  • 用户主动指定 web=false
```

#### 🎛️ 用户控制参数

| 参数 | 默认 | 行为 |
|---|---|---|
| `web=auto` | ✅ | 先尝试联网，失败自动回退到离线 |
| `web=true` |   | 仅联网模式（失败时报错） |
| `web=false` |   | 仅离线模式（跳过联网） |

> 💡 **开源原则**：本 Skill 不内置任何 API Key，所有联网通过宿主 Agent 的 WebSearch 工具完成。零依赖 = 任何 Agent 即装即用，联网能力取决于 Agent 配置。

详细策略：[`references/web-search-strategy.md`](references/web-search-strategy.md)
### Step 3 · 拆解 5 个核心点
```
TOURISM 模式：5 个子景点（自然 + 人文 + 美食 + 季节 + 小众）
FOOD    模式：5 个探店点（老字号 + 网红 + 苍蝇馆 + 私房 + 时令）
COMBO   模式：3 天 × 2 个景点 + 2 个餐厅 = 15-20 个点位
```

### Step 4 · 5 种文案风格（每个子项必填全 5 种 · 见 copywriting-formulas.md）

> ⚠️ **强约束（v1.1.0 起）**：旅游/美食/合并 模式下，**每个子项（A1-A5、B1-B5、合并后的所有子项）都必须输出完整的 A · 系列打卡 + B · 情绪共鸣 + C · 反差吸引 + D · 数字攻略 + E · 60秒沉浸脚本 共 5 种风格**。
>
> - 不是只给前 2 个或 3 个示范；
> - 不是只给其中一种风格的扩展版；
> - **所有 5 种风格 × 所有 N 个子项 = N × 5 条文案**，缺一不可。
>
> 例外：用户明确说「只要数字攻略型」时可只给 1 种（其他 4 种用「详见 copywriting-formulas.md」一笔带过）。
>
> 5 种风格定义见 [](references/copywriting-formulas.md)；自检清单见 [](references/output-template.md)。

### Step 5 · AI 生图 Prompt 套件
```
TOURISM：5 子景点 × 4 套 = 20 套（见 image-models-optimization.md）
FOOD   ：5 探店店 × 4 套 = 20 套（见 food-photo-prompts.md）
COMBO  ：合并去重 + 加 1 套「封面」
```

### Step 6 · 平台适配（共用）

### Step 7 · 输出方案（8 章节标准结构）

**TOURISM 模式输出**：与 travel 相同
**FOOD 模式输出**：与 food 相同  
**COMBO 模式输出**：
```
Day 1: 早 景点 A → 中 餐厅 X → 晚 景点 A 周边
Day 2: 早 景点 B → 中 餐厅 Y → 晚 ...
Day 3: 早 景点 C → 中 餐厅 Z → 返程

+ 8 章节标准内容
+ 合并 Day-by-Day 行程表
+ 合并预算表
+ 合并 prompt 套件
```

---

## 📐 输出结构

| 模式 | 章节结构 |
|---|---|
| TOURISM | 见 SKILL.md 7 步流程，与 travel 100% 一致 |
| FOOD    | 见 SKILL.md 7 步流程，与 food 100% 一致 |
| COMBO   | 在标准 8 章基础上 **加 3 章节**：Day-by-Day 行程 / 合并预算 / 合并 prompt 套件 |

---

## 🛡 合规

- AI 生成图必须带 `#AI生成` 标识
- 旅游推荐自测 / 美食推荐自测
- 价格以「实际为准」
- 食品安全敏感菜（生腌/野生菌）须标注风险

---

## 📁 项目结构

本仓库采用 **「单源双链」** 架构：

```
travel-and-food-skill/
├── SKILL.md                 # ← 唯一主入口
├── README.md
├── LICENSE                  # MIT
├── pyproject.toml           # name: travel-and-food-skill
├── Dockerfile
├── docker-compose.yml
├── requirements-api.txt
├── .env.example
├── .gitignore
├── CONTRIBUTING.md
├── references/
│   ├── places-and-cuisines.md   # ← 合并版（替代 destinations.md + cuisines.md）
│   ├── dining-types.md          # 软链（food 的）
│   ├── food-photo-prompts.md    # 软链（food 的）
│   ├── platforms.md             # 软链（travel 的）
│   ├── copywriting-formulas.md  # 软链（travel 的）
│   ├── image-models-optimization.md   # 软链（travel 的）
│   └── output-template.md       # 软链（travel 的）
├── examples/
│   ├── .../                       # 软链所有 travel + food 的 examples
├── scripts/
│   ├── install.sh                 # 复用 travel/install.sh
│   ├── search-destination.sh     # 软链
│   ├── make-output.sh             # 软链
│   └── api/                       # 软链
├── assets/
│   └── README.md                  # 占位
└── docs/
    ├── CHANGELOG.md
    └── GITHUB_UPLOAD_GUIDE.md
```

> 大量 `references/`、`examples/`、`scripts/api/` 文件**软链**到 2 个源仓库，**单点改动两 skill 都同步**，避免内容漂移。

---

## 🧪 测试样例

| 样例 | 模式 | 来源 |
|---|---|---|
| 宜宾 3 天 2 夜 | COMBO | [`examples/yibin-combined-output.md`](examples/yibin-combined-output.md) |
| 西安景点 + 美食 | TOURISM+FOOD | travel xian-output.md + 美食补充 |
| 成都美食 | FOOD | food chengdu-output.md |
| 洛阳景点 | TOURISM | travel luoyang-output.md |

---

> 本 skill 完整遵循《人工智能生成合成内容标识办法》及平台规则。
