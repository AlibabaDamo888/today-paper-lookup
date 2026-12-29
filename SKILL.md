---
name: paper-lookup
description: "多源查论文：跨 18 个学术源（PubMed、Europe PMC、arXiv、bioRxiv、OpenAlex 等）找文献、预印本、OA 全文与出处，带可复现的来源说明。用户说「查一下这个主题的论文」时用。"
metadata:
  version: "today.1"
  today:
    category: research
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# paper-lookup（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：「帮我找几篇关于 X 的论文」
- **用**：要 DOI、OA 全文链接、被引信息
- **用**：找某个作者/期刊的文献
- **不用**：要写整篇综述（用 literature-review）
- **不用**：要下载付费全文

## 怎么做

1. 把问题转成关键词 + 同义词 + 限定（年份/类型）。
2. 并行查多个公开源；去重后列出：标题、作者、年、期刊、DOI、OA 链接。
3. 按相关性/新近度排，说明为什么保留前几条。

## 规则

- 只报查到的；查不到就说没查到，不造 DOI。
