# Output Templates — 输出产物模板

本文档定义了 paper-discuss skill 支持的所有输出类型及其格式规范。

---

## Template 1: Paper Brief (论文概览)

**用途**: 读完论文后的 1 页纸速查卡片
**触发**: `read` 命令完成后自动生成

```markdown
# {Paper Title}

**Authors**: {Author List}
**Venue**: {Conference/Journal} ({Year})
**Link**: {URL}

---

## 一句话总结
{One-line summary in Chinese}

## 核心问题
{What problem does it solve? Why is it hard?}

## 方法概要
{Key technical approach in 2-3 sentences}

## 主要结果
| Benchmark | Metric | This Work | Previous SOTA | Gain |
|-----------|--------|-----------|---------------|------|
| ... | ... | ... | ... | ... |

## 我的评价
**优点**: {Top 2 strengths}
**不足**: {Top 2 weaknesses}
**推荐度**: ⭐⭐⭐⭐☆ / 5
**推荐给**: {Who would benefit most?}
```

---

## Template 2: Executive Summary (执行摘要)

**用途**: 向导师/领导/同事快速汇报
**触发**: `generate summary`

```markdown
# Executive Summary: {Paper Title}

## Background
{Context and motivation for this work (2-3 sentences)}

## Key Contribution
{The main novelty or advance (bullet points)}

## Technical Approach
{High-level method description, avoid excessive detail}

## Key Findings
{Most important results with numbers}

## Implications
{Why this matters for our team/project/field}

## Recommendation
{Suggested action: adopt / learn from / monitor / skip}
```

---

## Template 3: Critical Critique (批判性评审)

**用途**: 模拟同行评审或学术讨论
**触发**: `generate critique`

```markdown
# Critical Critique: {Paper Title}

## Overall Assessment
**Decision**: □ Strong Accept  □ Weak Accept  □ Borderline  □ Weak Reject  □ Strong Reject
**Confidence**: □ High  □ Medium  □ Low
**Summary**: {One paragraph overall judgment}

---

## Strengths

### S1. {Strength Title}
{Description with evidence from paper}
> _Reference: Section X.X, Page Y_

### S2. {Strength Title}
...

---

## Weaknesses

### W1. {Weakness Title}
{Description with evidence from paper}
> _Reference: Section X.X, Page Y_
**Severity**: □ Critical  □ Major  □ Minor
**Fixability**: □ Easy to fix  □ Requires significant work  □ Fundamental issue

### W2. {Weakness Title}
...

---

## Detailed Comments

### Clarity & Presentation
- Writing quality: ...
- Figure/Table effectiveness: ...
- Organization: ...

### Methodology
- Soundness: ...
- Novelty: ...
- Reproducibility: ...

### Experiments
- Appropriate baselines: ...
- Evaluation metrics: ...
- Statistical rigor: ...
- Ablation completeness: ...

### Impact & Significance
- Theoretical contribution: ...
- Practical value: ...
- Field advancement: ...

---

## Questions for Authors
{If this were a real review, what would you ask?}

1. Q: ...
   R: {Your suggested response or why this matters}
2. Q: ...
```

---

## Template 4: Gap Analysis (研究空白分析)

**用途**: 寻找未来研究方向
**触发**: `generate gap-analysis`

```markdown
# Gap Analysis: {Paper Title} & Related Work

## Scope Definition
{Define the problem space being analyzed}

## Current State of the Art

| Approach Category | Representative Works | Key Methods | Limitations |
|-------------------|---------------------|-------------|-------------|
| Category A | [P1], [P2], [This] | ... | ... |
| Category B | [P3] | ... | ... |
| Category C | [P4] | ... | ... |

## Identified Gaps

### Gap 1: {Gap Name}
**Description**: {What's missing?}
**Evidence**: {Why do we know this is a gap?}
**Potential Solution**: {Rough direction}
**Difficulty**: □ Easy  □ Medium  □ Hard
**Impact**: □ High  □ Medium  □ Low

### Gap 2: {Gap Name}
...

## Opportunity Matrix

| Gap | Difficulty | Impact | Priority | Your Fit? |
|-----|------------|--------|----------|-----------|
| Gap 1 | Med | High | ★★★ | □ Yes / □ No |
| Gap 2 | Easy | Med | ★★☆ | □ Yes / □ No |
| Gap 3 | Hard | High | ★★★ | □ Yes / □ No |

## Recommended Next Steps
{Based on your background and interests, which gaps to pursue}
```

---

## Template 5: Literature Map (文献图谱)

**用途**: 定位论文在领域中的位置
**触发**: `generate lit-map`

```markdown
# Literature Map: {Research Topic}

## Central Paper
→ **{This Paper}** ({Year})

## Relationship Map (Mermaid)

```mermaid
graph TD
    subgraph "Foundation"
        F1[Foundational Work 1 - Year]
        F2[Foundational Work 2 - Year]
    end
    
    subgraph "Direct Precursors"
        P1[Precursor A - Year]
        P2[Precursor B - Year]
        P3[Precursor C - Year]
    end
    
    subgraph "This Work"
        THIS[{This Paper - Year}]
    end
    
    subgraph "Competitors / Alternatives"
        C1[Competitor X - Year]
        C2[Competitor Y - Year]
    end
    
    subgraph "Descendants / Extensions"
        D1[Follow-up 1 - Year]
        D2[Follow-up 2 - Year]
    end
    
    F1 --> P1
    F2 --> P2
    P1 --> THIS
    P2 --> THIS
    P3 --> THIS
    C1 -.->|"alternative to"| THIS
    C2 -.->|"concurrent with"| THIS
    THIS --> D1
    THIS --> D2
```

## Timeline View

```
2018  |---- [F1] ----|
         |
2019  |              |---- [F2] ----|    |---- [P3] ----|
         |              |                 |
2020  |              |---- [P1] ----|     |---- [C1] ----|
         |              |                 |        |
2021  |              |    |---- [P2] ----|        |
         |              |    |                      |
2022  |              |    |         |---- [THIS] ----|  |---- [C2] ----|
         |              |    |         |      |
2023  |              |    |         |      |---- [D1] ----|
                              |                |
2024  |                              |--------- [D2] ----|
```

## Taxonomy View

| Dimension | Categories | This Paper's Position |
|-----------|-----------|----------------------|
| By Task | Classification / Generation / ... | ... |
| By Method | Supervised / Self-supervised / ... | ... |
| By Data | Image / Text / Multimodal / ... | ... |
| By Paradigm | Discriminative / Generative / ... | ... |

## Key Papers Summary

| # | Paper | Relation | One-line Takeaway |
|---|-------|----------|-------------------|
| 1 | [F1] | Foundation | ... |
| 2 | [P1] | Direct precursor | ... |
| 3 | [THIS] | **Current** | ... |
| 4 | [C1] | Competitor | ... |
```

---

## Template 6: Action Items (行动清单)

**用途**: 将论文转化为具体行动
**触发**: `generate actions`

```markdown
# Action Items: {Paper Title}

## Overview
**Generated**: {Date}
**Discussion participants**: {User + AI}
**Focus area**: {User's stated goal}

---

## Immediate Actions (This Week)

- [ ] **{Action item}**
  - **Why**: {Connection to paper}
  - **How**: {Specific steps}
  - **Estimate**: {Time needed}
  - **Output**: {Expected deliverable}

- [ ] **{Action item}**
  ...

## Short-term Goals (This Month)

- [ ] **{Goal}**
  - **Dependencies**: {Prerequisites}
  - **Milestones**: {Intermediate checkpoints}
  - **Success criteria**: {How to measure completion}

- [ ] **{Goal}**
  ...

## Long-term Directions (This Quarter)

→ **Direction 1**: {Description}
  - Relevant papers to read: [...]
  - Potential collaboration opportunities: ...
  - Risk factors: ...

→ **Direction 2**: {Description}
  ...

## Learning Path

Based on this discussion, recommended learning sequence:

```
Step 1: {Concept/Skill} → Resource: {URL or book}
  ↓
Step 2: {Concept/Skill} → Resource: {URL or book}
  ↓
Step 3: {Practice project} → Description: {...}
  ↓
Step 4: Apply to {User's actual project}
```

## Notes
{Any open questions, ideas to revisit, or topics for next discussion}
```

---

## Template 7: Comparison Matrix (论文对比)

**用途**: 对比多篇论文
**触发**: `compare` 命令

```markdown
# Paper Comparison: {Topic}

## Papers Compared

| # | Title | Year | Venue | Link |
|---|-------|------|-------|------|
| A | ... | ... | ... | ... |
| B | ... | ... | ... | ... |
| C | ... | ... | ... | ... |

## Side-by-Side Comparison

| Dimension | Paper A | Paper B | Paper C |
|-----------|---------|---------|---------|
| **Problem** | | | |
| **Key Method** | | | |
| **Main Result** | | | |
| **Dataset(s)** | | | |
| **Code Available** | | | |
| **Compute Cost** | | | |
| **Strength** | | | |
| **Weakness** | | | |
| **Novelty** | | | |
| **Reproducibility** | | | |
| **Practical Value** | | | |

## Relationship Graph

{Mermaid diagram showing relationships: builds-on / competes-with / complements}

## When to Use Which

| Scenario | Recommended Paper | Why |
|----------|------------------|-----|
| Need best accuracy | ... | ... |
| Limited compute budget | ... | ... |
| Quick prototyping | ... | ... |
| Production deployment | ... | ... |
| Theoretical understanding | ... | ... |

## Combined Insights
{What we learn from looking at these papers together that we wouldn't see individually}
```

---

## Quality Checklist

所有输出生成前，必须通过以下检查：

- [ ] 所有引用的内容都标注了出处（Section / Table / Figure）
- [ ] 数字和事实与原论文一致
- [ ] 中文术语首次出现附英文原文
- [ ] 个人观点与分析性内容明确区分
- [ ] 格式符合 Markdown 规范
- [ ] 无编造内容（不包含论文中没有的信息）
- [ ] Action Items 具体、可执行、有时间预期
