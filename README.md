# workspace-cleanup-skill

**A safe, human-in-the-loop AI Agent Skill for inspecting, cleaning up, archiving, and restoring temporary files in document, image, and data-analysis workspaces.**

一款面向 AI 文档生成、图片制作与数据分析工作区的**安全清理与归档 Skill**：自动保护成品与原始素材，先用人话说明每个文件用途，再通过点选卡片确认删除或打包归档，并支持随时从归档包中恢复过程稿。

[English](#english) | [中文说明](#中文说明)

---

## English

### Why This Skill?

AI-assisted workflows (generating reports, charts, HTML pages, or running data-analysis scripts) often leave behind dozens of intermediate CSVs, `.prev` backups, debug scripts, and unreferenced images. Deleting them manually is tedious, while blind auto-deletion risks losing reusable scripts or assets.

**`workspace-cleanup`** solves this with a **read-only preview + interactive confirmation + timestamped archive** workflow.

### Key Features

- **Strict Deliverable Protection**: Automatically protects `output/` deliverables, final documents (`.pdf`, `.docx`, `.xlsx`, `.pptx`, `.html`), original user uploads, configuration files, and any image or data file referenced by final outputs.
- **Plain-Language Previews**: Never shows bare filenames alone. Inspects file headers, sizes, timestamps, and reference links to explain *what* each file is and *why* it can be removed (including inline previews for opaque generated image filenames).
- **Interactive Multi-Select Confirmation**: Lets you pick individual files (or grouped siblings when >5 files exist) and choose between direct deletion, zip archiving, or a mixed mode—no manual typing required.
- **Timestamped Archiving & Easy Restore**: Archives selected files into `_archive/archive_YYYYMMDD_HHMM.zip` with a `manifest.txt` index so you can automatically locate and restore process files later.
- **Cross-Task Inventory**: Scans recent task workspaces to summarize reclaimable space and leftover intermediate files across projects.

### Installation & Usage

1. **Import `SKILL.md`** into your AI agent / skill manager (compatible with Codex, Gemini, Claude, and standard `SKILL.md`-based agent frameworks), or clone this repository:

    git clone https://github.com/YFan-L/workspace-cleanup-skill.git

2. **Trigger with natural prompts**:
   - *"Clean up temporary files in this project."*
   - *"Check which of my recent tasks still have leftover intermediate files."*
   - *"Restore the draft PDF from my previous cleanup archive."*

---

## 中文说明

### 解决什么问题？

让 AI 生成报告、配图、网页或跑数据分析后，工作区里常会残留大量中间表格、`.prev` 备份、调试脚本和未引用的候选图。手动一个个点开排查太费时间，直接全删又怕误删有用脚本或重要素材。

**`workspace-cleanup`** 通过 **只读预检 + 点选确认 + 带时间戳归档** 的机制，既保证零误删，又省去手动排查的麻烦。

### 核心特性

- **三重防误删保护**：默认锁定 `output/` 交付目录、最终成品文档（`.pdf`、`.docx`、`.xlsx`、`.pptx`、`.html`）、用户上传的原始素材、配置文件，以及被成品引用的图片/数据文件，绝不误碰。
- **人话说明 + 判定理由**：不只列文件名，而是自动读取文件大小、修改时间与内容摘要，写明“这是什么”“为什么建议删”；对随机编号的 AI 配图会直接展示缩略图，告别盲选。
- **零打字点选确认**：通过多选卡片逐个勾选文件（文件较多时自动将同类冗余文件合并成组），支持**直接删除**、**打包归档**或**分级混合处理**（缓存直接删、脚本单独归档）。
- **可追溯归档与自动恢复**：归档文件按精确时间戳保存为 `_archive/archive_YYYYMMDD_HHMM.zip` 并附带 `manifest.txt` 清单，后续随时可一句话自动检索并还原。
- **跨任务全局盘点**：支持一键扫描近期多个历史任务的残留文件与可释放空间，按需逐个清理。

### 使用方法

将仓库中的 `SKILL.md` 导入支持标准 `SKILL.md` 规范的 AI 助手或 Skill 管理器后，用自然语言即可触发：

- “帮我清理一下这个项目的临时文件”
- “看看最近哪些任务还有残留的中间文件没清”
- “把刚才归档的某个过程文件找回来”

---

## License

MIT License
