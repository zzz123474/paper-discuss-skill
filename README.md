# paper-discuss Skill

**学术论文阅读与深度讨论助手** — 从 URL 或 PDF 读取论文，进行苏格拉底式对话，生成有价值的分析内容。

## Version

v1.0.0

## 核心特性

| 特性 | 说明 |
|------|------|
| **多源输入** | ArXiv URL/ID、任意 PDF URL、本地 PDF 文件 |
| **6 层阅读模型** | Metadata → Abstract → Introduction → Method → Results → Discussion |
| **苏格拉底式讨论** | 4 阶段：理解检验 → 批判分析 → 联系拓展 → 综合行动 |
| **7 种输出模板** | Brief / Summary / Critique / Gap Analysis / Lit Map / Actions / Comparison |

## 与其他 Skill 的区别

| Skill | 主要功能 | 本 Skill 的差异 |
|-------|---------|----------------|
| **arxiv-reader** | ArXiv 论文分类与阅读笔记 | 支持非 ArXiv 来源 + 交互式讨论 + 多种输出 |
| **arxiv-watcher** | 搜索追踪最新论文 | 专注单篇深度阅读，而非批量发现 |
| **notebooklm-studio** | 生成播客/测验等学习产物 | 无需 Google NotebookLM，纯本地处理 |
| **citation-manager** | 引用管理格式化 | 聚焦理解与讨论，而非引用规范 |

## 文件结构

```
paper-discuss/
├── SKILL.md                           # 技能主文档（完整工作流）
├── README.md                          # 本文件
├── .gitignore                         # Git 忽略规则
└── references/
    ├── reading-guide.md               # 6 层阅读模型 + 提取模板
    ├── discussion-framework.md        # 苏格拉底式讨论框架（4 阶段）
    └── output-templates.md            # 7 种输出产物模板
```

## 快速开始

### 安装依赖

```bash
pip install "markitdown[pptx]" arxiv
```

### 使用方式

在 CodeBuddy 中加载 skill 后：

```
# 读取 ArXiv 论文
"帮我读一下这篇论文 https://arxiv.org/abs/2401.12345"

# 读取本地 PDF
"帮我读一下这个 PDF ./papers/attention.pdf"

# 开始讨论
"我们来讨论一下这篇论文的方法部分"

# 生成输出
"生成一份批判性评审"
"做一个研究空白分析"
"给我一个 action items 清单"

# 对比多篇论文
"对比这两篇论文"
```

## 工作流概览

```
Input (URL/PDF) → Text Extraction → 6-Layer Reading → Socratic Discussion → Output
     ↓                ↓                    ↓                     ↓                 ↓
  多源支持       markitdown/pdf      结构化笔记           4阶段提问引导       7种模板
```

## License

MIT
