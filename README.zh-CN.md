[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md)

<div align="center">

# Class Obsidian · Claudesidian Notes

**把课件、习题和论文整理成 Obsidian 笔记的 Claude Code 插件**

![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-D97757)
![Obsidian](https://img.shields.io/badge/Obsidian-Markdown-7C3AED?logo=obsidian&logoColor=white)
![Version](https://img.shields.io/badge/version-0.1.6-blue)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)

</div>

---

## 简介

本仓库把 `claudesidian-notes` 课程笔记插件打包成 **Claude Code 插件市场**，一条命令即可安装。插件包含 4 个技能、2 个批处理命令，以及模板、参考资料和共享 Python 脚本，覆盖“课件 → 讲义笔记 → 习题解答 → 原理总结”的完整学习流程。

原插件作者为 `iZHENGjy`。本仓库在其 v0.1.0 基础上增加了市场入口、安装说明、依赖清单与 macOS / Linux 支持，并持续改进讲义和习题的输出质量（见下方「更新记录」）。

## 功能

| 技能 | 作用 | 示例说法 |
|---|---|---|
| `ingest-lecture` | 把 PPT / PDF / 截图整理成按知识点组织的讲义笔记，并更新课程索引 | “整理这份讲义，课程代号 AIT201，写入课程笔记并更新索引。” |
| `ingest-tutorial` | 解习题集或往年试卷，每题按固定版式写出推导和答案 | “解这份 tutorial，写出推导过程并核对课程原理。” |
| `distill-principles` | 把一门课的全部讲义蒸馏成“第一原理 + 推导树 + 公式索引” | “把 AIT201 读薄，提炼第一原理和公式索引。” |
| `ingest-paper` | 把论文及补充材料转成 Markdown，核对图片并按 Figure 编号命名 | “整理这篇论文及补充材料。” |

| 命令 | 作用 |
|---|---|
| `/claudesidian-notes:distill-all` | 批量为还没有原理总结的课程生成 `<CODE>_principles.md` |
| `/claudesidian-notes:audit-tutorials <CODE>` | 用原理总结反向核对一门课的所有习题解答，汇总问题报告 |

## 安装

在 Claude Code 对话中运行：

```text
/plugin marketplace add zhy-ai0626/class_obsidian
/plugin install claudesidian-notes@class-obsidian
```

或在终端中安装到当前用户：

```bash
claude plugin marketplace add zhy-ai0626/class_obsidian
claude plugin install claudesidian-notes@class-obsidian --scope user
```

安装后重启 Claude Code，在 `/plugin` 中确认插件已启用。插件名为 `claudesidian-notes`，市场名为 `class-obsidian`。

### 安装脚本依赖

处理 PDF、PPT、Word、Excel 等材料需要额外的 Python 依赖：

```bash
git clone https://github.com/zhy-ai0626/class_obsidian.git
cd class_obsidian
python3 -m venv .venv
source .venv/bin/activate            # Windows：.venv\Scripts\Activate.ps1
python -m pip install -r plugins/claudesidian-notes/requirements.txt
```

在这个虚拟环境中进入笔记库目录，再启动 Claude Code。

使用 [MinerU](https://mineru.net/apiManage/token) 云端解析 PDF 时，在笔记库根目录的 `.env` 中配置 `MINERU_API_TOKEN`（或设置同名环境变量）。`.env` 已被 Git 忽略。

## 使用

在 Obsidian 笔记库根目录启动 Claude Code，说明课程代号、源材料和目标目录即可。默认课程目录为 `01_Projects/<CODE>_课名/`，`ingest-lecture` 也可以指定任意课程文件夹。

- 也可以用带命名空间的入口调用技能，例如 `/claudesidian-notes:ingest-lecture`
- `distill-all` 默认扫描 `01_Projects/CME*`，其他课程前缀请在对话中说明
- **在 Codex 中使用**：Codex 不会自动加载插件说明，请使用 [`docs/course-ingest-prompt.md`](docs/course-ingest-prompt.md) 中的提示词模板，复制 `---` 之后的全文、填好参数后发送

### 更新插件

```text
/plugin marketplace update class-obsidian
/plugin update claudesidian-notes@class-obsidian
```

## 项目结构

```text
.claude-plugin/marketplace.json     # 插件市场入口
plugins/claudesidian-notes/
├── .claude-plugin/plugin.json      # 插件清单
├── skills/                         # 4 个技能及其模板、参考资料
├── commands/                       # 2 个批处理命令
├── shared/scripts/                 # 公式提取、图片提取、MinerU 转换、反向校验等脚本
├── requirements.txt                # 脚本依赖
└── README.md                       # 原插件详细说明
docs/course-ingest-prompt.md        # Codex 等环境使用的提示词模板
```

## 更新记录

| 版本 | 变化 |
|---|---|
| v0.1.6 | `ingest-tutorial` 每题改为固定版式：中文翻译 → 原题截图 → 关键公式 / 规则 / 概念 → 已知条件 → 分步解题（末步验算）→ 答案框；易错点和英文简答默认折叠；新增按题号截取原题图 |
| v0.1.3 | `ingest-lecture` 新增讲解核查（逐段对照课件原图）、课件有误时的纠正规则、页码核实；命令改为 macOS / Linux 可用；支持任意课程文件夹；新增提示词模板 |
| v0.1.2 | `ingest-lecture` 改为“讲透优先”：直觉、动机、公式代入、过程演示、常见坑，并增加自检 |
| v0.1.1 | 增加 Claude Code 市场入口、安装说明和依赖清单，修正插件元数据 |
| v0.1.0 | 原插件（作者 `iZHENGjy`） |

## 致谢

感谢 [iZHENGjy](https://github.com/iZHENGjy) 开发了原版 `claudesidian-notes` 插件，为本项目打下了基础。

## 开发验证

```bash
claude plugin validate .
claude plugin validate plugins/claudesidian-notes
```

参考：[Claude Code 插件市场文档](https://code.claude.com/docs/en/plugin-marketplaces) · [插件结构文档](https://code.claude.com/docs/en/plugins-reference)
