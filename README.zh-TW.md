[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文**

<div align="center">

# Class Obsidian · Claudesidian Notes

**把課件、習題和論文整理成 Obsidian 筆記的 Claude Code 外掛**

![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-D97757)
![Obsidian](https://img.shields.io/badge/Obsidian-Markdown-7C3AED?logo=obsidian&logoColor=white)
![Version](https://img.shields.io/badge/version-0.1.6-blue)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)

</div>

---

## 簡介

本儲存庫把 `claudesidian-notes` 課程筆記外掛打包成 **Claude Code 外掛市場**，一條命令即可安裝。外掛包含 4 個技能、2 個批處理命令，以及模板、參考資料和共享 Python 指令碼，覆蓋「課件 → 講義筆記 → 習題解答 → 原理總結」的完整學習流程。

原外掛作者為 `iZHENGjy`。本儲存庫在其 v0.1.0 基礎上增加了市場入口、安裝說明、依賴清單與 macOS / Linux 支援，並持續改進講義和習題的輸出質量（見下方「更新記錄」）。

## 功能

| 技能 | 作用 | 示例說法 |
|---|---|---|
| `ingest-lecture` | 把 PPT / PDF / 截圖整理成按知識點組織的講義筆記，並更新課程索引 | 「整理這份講義，課程代號 AIT201，寫入課程筆記並更新索引。」 |
| `ingest-tutorial` | 解習題集或往年試卷，每題按固定版式寫出推導和答案 | 「解這份 tutorial，寫出推導過程並核對課程原理。」 |
| `distill-principles` | 把一門課的全部講義蒸餾成「第一原理 + 推導樹 + 公式索引」 | 「把 AIT201 讀薄，提煉第一原理和公式索引。」 |
| `ingest-paper` | 把論文及補充材料轉成 Markdown，核對圖片並按 Figure 編號命名 | 「整理這篇論文及補充材料。」 |

| 命令 | 作用 |
|---|---|
| `/claudesidian-notes:distill-all` | 批次為還沒有原理總結的課程生成 `<CODE>_principles.md` |
| `/claudesidian-notes:audit-tutorials <CODE>` | 用原理總結反向核對一門課的所有習題解答，彙總問題報告 |

## 安裝

在 Claude Code 對話中執行：

```text
/plugin marketplace add zhy-ai0626/class_obsidian
/plugin install claudesidian-notes@class-obsidian
```

或在終端中安裝到當前使用者：

```bash
claude plugin marketplace add zhy-ai0626/class_obsidian
claude plugin install claudesidian-notes@class-obsidian --scope user
```

安裝後重啟 Claude Code，在 `/plugin` 中確認外掛已啟用。外掛名為 `claudesidian-notes`，市場名為 `class-obsidian`。

### 安裝指令碼依賴

處理 PDF、PPT、Word、Excel 等材料需要額外的 Python 依賴：

```bash
git clone https://github.com/zhy-ai0626/class_obsidian.git
cd class_obsidian
python3 -m venv .venv
source .venv/bin/activate            # Windows：.venv\Scripts\Activate.ps1
python -m pip install -r plugins/claudesidian-notes/requirements.txt
```

在這個虛擬環境中進入筆記庫目錄，再啟動 Claude Code。

使用 [MinerU](https://mineru.net/apiManage/token) 雲端解析 PDF 時，在筆記庫根目錄的 `.env` 中配置 `MINERU_API_TOKEN`（或設定同名環境變數）。`.env` 已被 Git 忽略。

## 使用

在 Obsidian 筆記庫根目錄啟動 Claude Code，說明課程代號、源材料和目標目錄即可。預設課程目錄為 `01_Projects/<CODE>_课名/`，`ingest-lecture` 也可以指定任意課程資料夾。

- 也可以用帶名稱空間的入口呼叫技能，例如 `/claudesidian-notes:ingest-lecture`
- `distill-all` 預設掃描 `01_Projects/CME*`，其他課程字首請在對話中說明
- **在 Codex 中使用**：Codex 不會自動載入外掛說明，請使用 [`docs/course-ingest-prompt.md`](docs/course-ingest-prompt.md) 中的提示詞模板，複製 `---` 之後的全文、填好參數後傳送

### 更新外掛

```text
/plugin marketplace update class-obsidian
/plugin update claudesidian-notes@class-obsidian
```

## 專案結構

```text
.claude-plugin/marketplace.json     # 外掛市場入口
plugins/claudesidian-notes/
├── .claude-plugin/plugin.json      # 外掛清單
├── skills/                         # 4 個技能及其模板、參考資料
├── commands/                       # 2 個批處理命令
├── shared/scripts/                 # 公式提取、圖片提取、MinerU 轉換、反向校驗等指令碼
├── requirements.txt                # 指令碼依賴
└── README.md                       # 原外掛詳細說明
docs/course-ingest-prompt.md        # Codex 等環境使用的提示詞模板
```

## 更新記錄

| 版本 | 變化 |
|---|---|
| v0.1.6 | `ingest-tutorial` 每題改為固定版式：中文翻譯 → 原題截圖 → 關鍵公式 / 規則 / 概念 → 已知條件 → 分步解題（末步驗算）→ 答案框；易錯點和英文簡答預設摺疊；新增按題號擷取原題圖 |
| v0.1.3 | `ingest-lecture` 新增講解核查（逐段對照課件原圖）、課件有誤時的糾正規則、頁碼核實；命令改為 macOS / Linux 可用；支援任意課程資料夾；新增提示詞模板 |
| v0.1.2 | `ingest-lecture` 改為「講透優先」：直覺、動機、公式代入、過程演示、常見坑，並增加自檢 |
| v0.1.1 | 增加 Claude Code 市場入口、安裝說明和依賴清單，修正外掛後設資料 |
| v0.1.0 | 原外掛（作者 `iZHENGjy`） |

## 致謝

感謝 [iZHENGjy](https://github.com/iZHENGjy) 開發了原版 `claudesidian-notes` 外掛，為本專案奠定了基礎。

## 開發驗證

```bash
claude plugin validate .
claude plugin validate plugins/claudesidian-notes
```

參考：[Claude Code 外掛市場文件](https://code.claude.com/docs/en/plugin-marketplaces) · [外掛結構文件](https://code.claude.com/docs/en/plugins-reference)
