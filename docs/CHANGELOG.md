# Changelog

## [v1.1.0] - 2026-07-20

### 🐛 修复（issue: 每个子项必须有 5 种风格）

**问题**：v1.0.0 输出的样例（如 `yibin-combined-output.md`）中，只有 A1 / B1 等少数子项带 5 种风格（A 系列打卡 / B 情绪共鸣 / C 反差吸引 / D 数字攻略 / E 60 秒沉浸脚本），其余 A2-A5、B2-B5 缺失或只给 1 种。导致用户拿到的方案**5 风格不全**，无法多平台分发。

**修复**：

1. **`SKILL.md` Step 4 强化强约束**：明确写「v1.1.0 起每个子项必须输出完整 5 种风格」，并加例外条款（用户明确说「只要 X 型」时只给 1 种）。
2. **`references/output-template.md` 自检清单升级 7 项 → 8 项**：
   - 第 4 条从「文案 ≥3 种风格」改为「文案 = 5 种风格 × 全子项（强制）」
   - 新增第 8 条 grep 验证：「`grep -c` 5 种风格计数应 ≥ 子项数」
   - 文案风格数量小节明确禁止项（❌ 不允许只给前 2-3 个子项 5 风格 / ❌ 不允许全给在 A1 一个子项里）
   - 字数预算同步更新（单子项 200-350 → 350-500，总 1500-2500 → 2500-4000）
3. **新增 `examples/nanxi-full-styles-output.md`**（31 KB / 881 行）：
   - 南溪区完整 COMBO 模式示范
   - **10 个子项（A1-A5 + B1-B5）× 5 风格 = 50 条文案**，全部完整
   - 用作 v1.1.0 5 风格强制规范的官方金标准
4. **`docs/CHANGELOG.md` 记录本次修复**

**验证**：
```bash
$ grep -c "A · 系列打卡型" examples/nanxi-full-styles-output.md  # 10
$ grep -c "B · 情绪共鸣型" examples/nanxi-full-styles-output.md  # 10
$ grep -c "C · 反差吸引型" examples/nanxi-full-styles-output.md  # 10
$ grep -c "D · 数字攻略型" examples/nanxi-full-styles-output.md  # 10
$ grep -c "E · 60 秒沉浸脚本" examples/nanxi-full-styles-output.md  # 10
```

**License**: MIT
**向后兼容**：是（v1.0.0 样例仍可用，只是新方案必须按 v1.1.0 规范）

---

## [v1.0.0] - 2026-07-19

### ✨ 首发版（合并版）

完整合并 [`travel-social-content`](https://github.com/bethel-mark/travel-social-content) + [`food-social-content`](https://github.com/bethel-mark/food-social-content) 两个 Skill：

**架构亮点 — 双源 symlink**：
- `references/` 6 个共用文件用 symlink 指向两个源仓库
- `scripts/api/` 整个目录用 symlink 复用
- `examples/` 9 个城市样例用 symlink 复用
- 唯一新文件：`SKILL.md`（统一版带路由逻辑）+ `references/places-and-cuisines.md`（合并速查）

**Skill 能力**：
- 🎯 输入路由：`tourism / food / combo / auto` 4 模式
- 📚 共用 references：7 个（platforms / copywriting / image-models / output-template / dining-types / food-photo-prompts / places-and-cuisines）
- 📝 共用 examples：9 个（6 旅游 + 3 美食 + 1 combined demo）
- 🛠 scripts：复用 install.sh + search-destination.sh + make-output.sh + api 全部

**第 3 个测试输入**：
- single tourism → 5 子景点
- single food    → 5 探店点 × 4 维度选店
- combo         → 上面 + Day-by-Day + 合并预算

**License**: MIT
**合规**: 遵守《人工智能生成合成内容标识办法》及平台规则
