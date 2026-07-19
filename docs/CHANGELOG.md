# Changelog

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
