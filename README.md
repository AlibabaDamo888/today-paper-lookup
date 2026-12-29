# today-paper-lookup

```yaml
skill: paper-lookup
repo: https://github.com/AlibabaDamo888/today-paper-lookup
for: Today (todayai.cn) local skill
category: research
what: "多源查论文：跨 18 个学术源（PubMed、Europe PMC、arXiv、bioRxiv、OpenAlex 等）找文献、预印本、OA 全文与出处，带可复现的来源说明。"
use_when:
  - "「帮我找几篇关于 X 的论文」"
  - "要 DOI、OA 全文链接、被引信息"
  - "找某个作者/期刊的文献"
not_for:
  - "要写整篇综述（用 literature-review）"
  - "要下载付费全文"
triggers:
  - "查一下这个主题的论文"
  - "找几篇开放获取的"
  - "这个 DOI 的出处"
skill_path: ~/.today/skills/user/paper-lookup/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-paper-lookup.git ~/.today/skills/user/paper-lookup
commands:
  - "读 references/upstream-skill.md 的完整流程（K-Dense-AI/scientific-agent-skills）"
input: "主题/关键词或稿件片段"
output: "文献列表（带 DOI 与链接）"
runtime: "纯提示词（必要的数据查询可联网）"
upstream: https://github.com/K-Dense-AI/scientific-agent-skills
upstream_stars: "61,987"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)（2026-12-28：61,987 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-paper-lookup.git ~/.today/skills/user/paper-lookup
```

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词，无本地脚本；YAML 摘要已校验可解析。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)

## 许可证

MIT，见 `LICENSE`。
