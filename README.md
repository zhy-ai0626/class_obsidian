**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

<div align="center">

# Class Obsidian · Claudesidian Notes

**A Claude Code plugin that turns lecture slides, problem sets and papers into Obsidian notes**

![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-D97757)
![Obsidian](https://img.shields.io/badge/Obsidian-Markdown-7C3AED?logo=obsidian&logoColor=white)
![Version](https://img.shields.io/badge/version-0.1.6-blue)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)

</div>

---

## Overview

This repository packages the `claudesidian-notes` course-notes plugin as a **Claude Code plugin marketplace**, installable with one command. The plugin has 4 skills, 2 batch commands, plus templates, references and shared Python scripts, covering the full study loop: slides → lecture notes → worked solutions → first-principles summary.

The original plugin is by `iZHENGjy`. Starting from its v0.1.0, this repository adds a marketplace entry, install docs, a dependency list and macOS / Linux support, and keeps improving the quality of lecture and tutorial output (see "Changelog" below).

The skills write notes in Chinese.

## Features

| Skill | What it does | Example prompt |
|---|---|---|
| `ingest-lecture` | Turns PPT / PDF / screenshots into lecture notes organized by concept, and updates the course index | "Process these slides for course AIT201, write the notes and update the index." |
| `ingest-tutorial` | Solves a problem set or past paper, with each question in a fixed derivation-and-answer format | "Solve this tutorial, show the derivations and check them against the course principles." |
| `distill-principles` | Distills all of a course's lecture notes into first principles + derivation tree + formula index | "Distill AIT201 into first principles and a formula index." |
| `ingest-paper` | Converts a paper and its supplementary material to Markdown, verifying figures and naming them by figure number | "Process this paper and its supplementary material." |

| Command | What it does |
|---|---|
| `/claudesidian-notes:distill-all` | Generates `<CODE>_principles.md` for every course that doesn't have one yet |
| `/claudesidian-notes:audit-tutorials <CODE>` | Cross-checks all tutorial solutions of a course against its principles summary and reports issues |

## Installation

In a Claude Code chat:

```text
/plugin marketplace add zhy-ai0626/class_obsidian
/plugin install claudesidian-notes@class-obsidian
```

Or from a terminal, for the current user:

```bash
claude plugin marketplace add zhy-ai0626/class_obsidian
claude plugin install claudesidian-notes@class-obsidian --scope user
```

Restart Claude Code and confirm the plugin is enabled under `/plugin`. The plugin is `claudesidian-notes`; the marketplace is `class-obsidian`.

### Script dependencies

Processing PDF, PPT, Word and Excel files needs extra Python packages:

```bash
git clone https://github.com/zhy-ai0626/class_obsidian.git
cd class_obsidian
python3 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\Activate.ps1
python -m pip install -r plugins/claudesidian-notes/requirements.txt
```

Activate this virtual environment, go to your vault, then start Claude Code.

For cloud PDF parsing with [MinerU](https://mineru.net/apiManage/token), set `MINERU_API_TOKEN` in a `.env` file at the vault root (or as an environment variable). `.env` is git-ignored.

## Usage

Start Claude Code at the root of your Obsidian vault and give the course code, the source material and the target folder. The default course folder is `01_Projects/<CODE>_<course name>/`; `ingest-lecture` can also target any folder.

- Skills can also be called with the namespaced entry, e.g. `/claudesidian-notes:ingest-lecture`
- `distill-all` scans `01_Projects/CME*` by default; tell Claude if your course prefixes differ
- **Using Codex**: Codex does not load plugin instructions automatically. Use the prompt template in [`docs/course-ingest-prompt.md`](docs/course-ingest-prompt.md): copy everything after `---`, fill in the parameters and send

### Updating

```text
/plugin marketplace update class-obsidian
/plugin update claudesidian-notes@class-obsidian
```

## Project Structure

```text
.claude-plugin/marketplace.json     # Marketplace entry
plugins/claudesidian-notes/
├── .claude-plugin/plugin.json      # Plugin manifest
├── skills/                         # 4 skills with templates and references
├── commands/                       # 2 batch commands
├── shared/scripts/                 # Formula / image extraction, MinerU conversion, reverse audit, etc.
├── requirements.txt                # Script dependencies
└── README.md                       # Original plugin documentation
docs/course-ingest-prompt.md        # Prompt template for Codex and other agents
```

## Changelog

| Version | Changes |
|---|---|
| v0.1.6 | `ingest-tutorial` uses a fixed per-question layout: Chinese translation → original question screenshot → key formulas / rules / concepts → givens → step-by-step solution (with a final check) → answer box; pitfalls and English summary collapsed by default; adds cropping of the original question image by number |
| v0.1.3 | `ingest-lecture` adds explanation verification (paragraph by paragraph against the slide images), correction rules for slide errors, page-number checks; commands work on macOS / Linux; any course folder supported; adds the prompt template |
| v0.1.2 | `ingest-lecture` becomes "explain it thoroughly": intuition, motivation, worked substitution, process walkthroughs, common pitfalls, plus a self-check |
| v0.1.1 | Adds the Claude Code marketplace entry, install docs and dependency list; fixes plugin metadata |
| v0.1.0 | Original plugin by `iZHENGjy` |

## Acknowledgments

Thank you to [iZHENGjy](https://github.com/iZHENGjy) for creating the original `claudesidian-notes` plugin that this project builds on.

## Development

```bash
claude plugin validate .
claude plugin validate plugins/claudesidian-notes
```

References: [Claude Code plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces) · [Plugins reference](https://code.claude.com/docs/en/plugins-reference)
