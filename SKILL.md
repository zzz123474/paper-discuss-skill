---
name: paper-discuss
description: "Read academic papers from URL or PDF, engage in deep Socratic discussion, and generate valuable outputs (summaries, critiques, research gaps, literature maps, actionable insights). Supports ArXiv, direct PDF URLs, and local PDF files. Triggers on: paper, 论文, academic, research paper, read paper, discuss paper, analyze paper."
description_zh: "论文阅读与讨论助手：从 URL 或 PDF 阅读论文，进行苏格拉底式深度对话，生成有价值的分析内容"
description_en: "Academic paper reader & Socratic discussion partner with multi-format output generation"
version: 1.0.0
license: MIT
metadata:
  category: research
  sources:
    - https://arxiv.org
    - https://github.com/microsoft/markitdown
---

# Paper Discuss — 学术论文阅读与深度讨论

## Overview

这是一个**交互式学术论文阅读和讨论 Skill**。不同于简单的摘要工具，本 Skill 的核心价值在于：

1. **多源输入** — 支持 ArXiv URL/ID、任意 PDF URL、本地 PDF 文件
2. **结构化阅读** — 按照学术规范分层提取信息（背景→方法→实验→结论）
3. **苏格拉底式讨论** — 通过提问引导深度思考，而非被动接收
4. **多维度输出** — 生成摘要、批判性分析、研究空白、文献图谱、可执行洞察

## Quick Reference

| 任务 | 方法 | 触发词 |
|------|------|--------|
| **读取 ArXiv 论文** | `python -m arxiv {id_or_url}` + markitdown | "读这篇 arxiv 论文" |
| **读取 PDF 论文** | `python -m markitdown file.pdf` | "读这个 PDF" |
| **从 URL 获取 PDF** | web_fetch → 临时文件 → markitdown | "分析这个链接的论文" |
| **开始讨论** | 使用 [Discussion Framework](references/discussion-framework.md) | "我们来讨论一下" |
| **生成报告** | 使用 [Output Templates](references/output-templates.md) | "生成分析报告" |

## Reference Files

| File | Contents |
|------|----------|
| [reading-guide.md](references/reading-guide.md) | 结构化阅读方法论：6 层阅读模型、关键信息提取模板、速读/精读策略 |
| [discussion-framework.md](references/discussion-framework.md) | 苏格拉底式讨论框架：提问策略、讨论阶段、深度挖掘技巧 |
| [output-templates.md](references/output-templates.md) | 输出模板：executive summary、critique、gap analysis、lit map、action items |

---

## Workflow

### Phase 1: Input & Preprocessing

**Step 1.1 — 确定输入来源**

```
用户提供的是什么？
├── ArXiv ID (如 2401.12345)
│   └── 使用 arxiv 库获取元数据 + PDF
├── ArXiv URL (如 https://arxiv.org/abs/2401.12345)
│   └── 解析 ID，同上
├── 直接 PDF URL
│   └── 下载到临时文件
├── 本地 PDF 文件路径
│   └── 直接使用
└── 其他 URL（可能包含论文）
    └── web_fetch 判断内容类型
```

**Step 1.2 — 提取文本**

```bash
# 方案 A: 使用 markitdown（推荐，支持 PDF/Word/PPTX）
python -m markitdown input.pdf > /tmp/paper_text.md

# 方案 B: 使用 pdf skill（如果已安装）
# 见 nano-pdf 或其他 PDF 处理工具

# 方案 C: ArXiv 特殊处理（获取 LaTeX 源码，质量更高）
# 见 arxiv-reader skill 的 arxiv-to-prompt 方法
```

**Step 1.3 — 预检**

在进入正式阅读前，快速验证：
- [ ] 文本是否成功提取（非空且长度合理）
- [ ] 是否包含典型的论文结构（Abstract, Introduction, Method 等）
- [ ] 如果提取失败，尝试备用方案或告知用户

### Phase 2: Structured Reading

使用 **[Reading Guide](references/reading-guide.md)** 中的 **6-Layer Reading Model**：

```
Layer 1: Metadata     ← 标题、作者、机构、发表时间、期刊/会议
Layer 2: Abstract     ← 核心问题、方法概要、主要结论
Layer 3: Introduction ← 研究动机、问题定义、贡献声明
Layer 4: Method        ← 技术路线、实验设置、数据集
Layer 5: Results       ← 主要实验结果、对比基线、消融实验
Layer 6: Discussion    ← 局限性、未来工作、影响分析
```

**输出**: 内部结构化笔记（不直接展示给用户，作为后续讨论的基础）

### Phase 3: Interactive Discussion

这是本 Skill **最核心的差异点**。

使用 **[Discussion Framework](references/discussion-framework.md)** 引导用户进行深度思考：

#### Stage 1: Understanding Check (理解检验)

> 目标：确认用户是否抓住了论文的核心思想

**提问示例**：
- "如果用一句话向你的同事介绍这篇论文，你会怎么说？"
- "作者声称的主要贡献是什么？你认为哪个最有价值？"
- "这篇论文解决的核心问题是什么？它为什么重要？"

#### Stage 2: Critical Analysis (批判性分析)

> 目标：培养用户的批判性思维

**提问示例**：
- "Method 部分的假设在实际场景中容易满足吗？"
- "Results 中哪个图表最能说服你？哪个最不能？"
- "如果你是 reviewer，你会接受还是拒绝这篇论文？为什么？"

#### Stage 3: Connection & Extension (联系与拓展)

> 目标：将论文知识与用户的研究/工作联系起来

**提问示例**：
- "这篇论文的方法可以应用到你当前的项目中吗？怎么做？"
- "Related Work 中哪篇论文和这篇最互补？哪篇最有竞争关系？"
- "基于这篇论文，你能想到什么 follow-up 研究方向？"

#### Stage 4: Synthesis (综合)

> 目标：帮助用户形成自己的观点和行动计划

**输出**: 用户对论文的个人理解和下一步行动

### Phase 4: Output Generation

根据用户需求，使用 **[Output Templates](references/output-templates.md)** 生成结构化文档：

| 输出类型 | 适用场景 | 格式 |
|----------|---------|------|
| **Executive Summary** | 快速了解论文要点 | Markdown |
| **Critical Critique** | 深度学术评价 | Markdown |
| **Gap Analysis** | 寻找研究方向 | Markdown + 表格 |
| **Literature Map** | 定位论文在领域中的位置 | Mermaid 图 |
| **Action Items** | 将论文转化为行动 | Checklist |

---

## Commands

### `read` — 读取并分析论文

```
用户: "帮我读一下这篇论文 {URL或文件路径}"
```

**执行流程**：
1. 检测输入类型（ArXiv ID/URL / PDF URL / 本地文件）
2. 提取文本内容
3. 执行 6-Layer 结构化阅读
4. 生成 **Paper Brief**（1 页纸概览）展示给用户
5. 询问是否要深入讨论

### `discuss` — 开始/继续讨论

```
用户: "我们来讨论一下" / "我对 XX 有疑问"
```

**执行流程**：
1. 确定讨论阶段（根据已有上下文）
2. 从 [Discussion Framework](references/discussion-framework.md) 选择合适的提问
3. 回应用户的观点并提供反馈
4. 记录讨论要点

### `generate` — 生成输出产物

```
用户: "生成一份分析报告" / "帮我写个 critique"
```

**执行流程**：
1. 确认输出类型
2. 使用对应模板填充内容
3. 结合讨论中的用户观点进行个性化调整
4. 输出文件

### `compare` — 对比多篇论文

```
用户: "对比这两篇论文" / "这几篇论文的关系是什么"
```

**执行流程**：
1. 分别读取每篇论文的 Layer 1-3 信息
2. 生成对比矩阵（方法、数据集、结论、优劣）
3. 指出互补/竞争/继承关系

---

## Dependencies

### Required

```bash
# PDF 文本提取
pip install "markitdown[pptx]"

# ArXiv API 访问（可选，用于 ArXiv 论文）
pip install arxiv
```

### Optional (Enhanced)

```bash
# 更好的 PDF 解析
pip install pymupdf  # fitz

# LaTeX 源码解析（ArXiv 论文质量更高）
pip install arxiv-to-prompt

# 向量搜索（多篇论文时做相似度分析）
pip install sentence-transformers
```

---

## Output Structure

当用户请求生成文件时，按以下结构组织：

```
paper-discuss-output/
├── {paper_id}/
│   ├── brief.md              # 1 页纸概览
│   ├── reading-notes.md      # 完整阅读笔记
│   ├── discussion-log.md     # 讨论记录
│   └── outputs/
│       ├── summary.md        # Executive Summary
│       ├── critique.md       # Critical Critique
│       ├── gap-analysis.md   # Gap Analysis
│       ├── lit-map.md        # Literature Map
│       └── actions.md        # Action Items
└── comparisons/              # （如有）论文对比
    └── {topic}-compare.md
```

---

## Integration with Other Skills

本 Skill 可以与其他 Skill 组合使用以增强功能：

| 组合 Skill | 增强能力 | 用法 |
|------------|---------|------|
| **arxiv-reader** | ArXiv LaTeX 源码解析 | 当 markitdown 提取质量不佳时回退 |
| **citation-manager** | 自动生成参考文献列表 | 在生成 report 时引用相关文献 |
| **notebooklm-studio** | 生成播客/测验等学习产物 | 讨论结束后生成辅助学习材料 |
| **education** | 生成抽认卡/测验 | 将论文核心概念转化为记忆卡片 |
| **perplexity** | 联网查证论文中的事实声明 | 讨论中发现可疑结论时验证 |
| **obsidian / qmd** | 笔记持久化存储 | 将阅读笔记存入知识库 |

---

## Quality Standards

### 阅读质量

- **绝不编造**：所有总结必须基于论文原文，标注具体段落
- **区分事实与推断**：明确哪些是作者说的，哪些是你的解读
- **保留关键细节**：数字、公式名、数据集名称不应被泛化

### 讨论质量

- **开放性问题优先**：避免 Yes/No 问题，鼓励用户表达完整想法
- **等待用户回应**：不要连续抛出多个问题
- **承认不确定性**：如果某个问题没有标准答案，坦诚说明
- **尊重用户判断**：即使用户的理解与你不同，先理解再纠正

### 输出质量

- **中文术语一致性**：首次出现时附英文原文（如：消融实验 (Ablation Study)）
- **格式规范**：使用 Markdown 标题层级、表格、代码块
- **可操作性**：Action Items 必须是具体的、可执行的步骤

---

## Anti-Patterns (Don't Do These)

- **不要只做摘要**：用户可以用任何工具获取摘要，你的价值在于讨论
- **不要一次性输出全部内容**：分阶段展示，避免信息过载
- **不要假装理解**：遇到不确定的内容诚实告知，而非编造解释
- **不要忽略用户的领域知识**：将讨论建立在用户已有的知识基础上
- **不要过度技术化或过度简化**：根据用户的背景动态调整深度
