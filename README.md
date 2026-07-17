# 说人话（中译中）Skill

把难懂内容翻译成用户能理解、能复述、能迁移、能汇报的话。

这个 Skill 适合 Claude Code、Codex 或其他 Agent 环境，用来做概念解释、新闻解读、跨领域学习、技术名词学习、费曼测试、学习卡片保存和汇报表达润色。

## 适合谁

- 看专业文章、行业新闻、政策报告时经常“字都认识但意思不明白”的人。
- 需要快速学习跨领域知识的执行者、产品经理、运营、销售、管理者、创作者。
- 想把技术名词讲给非技术同事、老板、客户的人。
- 需要把普通表达改成更专业、更适合汇报的人。
- 想用费曼技巧确认自己是否真懂的人。

## 能做什么

### 1. 用寓言解释概念

```text
用寓言解释“复利”，不要直接点破，最后再解析。
```

### 2. 跨领域文章/新闻翻译

```text
我是销售，帮我把这段 AI 新闻说人话解释一下：{粘贴原文}
```

### 3. 技术名词三段式学习

```text
解释 RAG：是什么、能做什么、有哪些坑。
```

### 4. 费曼技巧互动测试

```text
讲完之后考我，看看我是不是真的懂了。
```

### 5. 保存学习卡片

```text
把这个知识点保存成一张 Markdown 学习卡片。
```

### 6. 反向说人话

```text
把“我们把客户问题整理了一下，后面会更快处理”改成适合给老板汇报的专业表达。
```

## Claude Code 安装

把仓库克隆到 Claude skills 目录：

```bash
git clone https://github.com/morningisle/shuo-ren-hua.git ~/.claude/skills/说人话
```

然后在 Claude Code 中直接说：

```text
用说人话解释一下“零信任架构”。
```

或：

```text
/说人话 用寓言解释“边际成本”。
```

## Codex 使用

Codex 或其他 Agent 环境可以读取本仓库的 `AGENTS.md` 作为项目规则，再参考 `SKILL.md` 和 `references/` 执行。

最小使用方式：

1. 把本仓库放到项目中或作为上下文提供给 Agent。
2. 让 Agent 读取 `AGENTS.md`。
3. 按需求读取 `references/allegory.md`、`references/feynman.md` 等规则。

## 目录结构

```text
说人话/
├── SKILL.md
├── README.md
├── AGENTS.md
├── LICENSE
├── .gitignore
├── references/
│   ├── modes.md
│   ├── allegory.md
│   ├── feynman.md
│   ├── output-templates.md
│   └── card-format.md
└── examples/
    ├── allegory-concept.md
    ├── news-explain.md
    ├── term-learning.md
    └── reverse-professional.md
```

## 能力边界

- 解释不等于事实核验。遇到新闻、政策、论文时，Skill 会区分原文事实、合理解释和不确定部分。
- 不编造来源、数据、论文或案例。
- 反向说人话会让表达更专业，但不会夸大真实成果。
- 默认不保存用户学习内容；只有用户明确要求保存时才写入本地文件。

## License

MIT
