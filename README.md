# HSK 3.0 (Levels 1–4) — Obsidian Graph & Character Hub Explorer
**คลังคำศัพท์จีน HSK 3.0 ระดับ 1–4 แบบกราฟใยแมงมุม (สไตล์ Obsidian) พร้อมหมวดผสมคำตามรากศัพท์และคำแปลภาษาไทย**

[English](#english) | [ภาษาไทย](#ภาษาไทย)

---

## English

An interactive, Dark Minimal vocabulary explorer and knowledge graph for **HSK 3.0 Levels 1–4 (2,000 entries total)** with Thai translations. Inspired by Obsidian's Graph View, it links Chinese words that share the same characters so learners can visually explore character roots and word families—and export the filtered vocabulary directly as Markdown notes for Obsidian.

### Key Features
- **Complete HSK 3.0 (Levels 1–4) Coverage (2,000 Entries):**
  - 🔴 **HSK 1** (Red): 300 entries
  - 🟡 **HSK 2** (Yellow): 200 entries
  - 🟠 **HSK 3** (Orange): 500 entries
  - 🟢 **HSK 4** (Green): 1,000 entries
- **Multi-Level Mixing & Filtering:** Toggle individual levels (`HSK 1`–`4`) on or off independently, or combine levels (e.g., `HSK 1 + 2` or `HSK 1–4`) to trace how basic characters expand into higher-level compound words.
- **Stable Interactive Force Graph:**
  - Links words via shared Chinese characters (`Character-based linking`).
  - Multiple graph scopes: **Balanced (Stable)**, **Character Hubs Only**, **Local Focus**, and **All**.
  - **Pinyin Toggle (`Pinyin: ON / OFF`):** Hide Pinyin across the graph, sidebar, hubs, table, and note inspector for active recall practice.
- **Character Hubs View (`หมวดผสมคำ`):** Groups every root character with all compound words formed from it, tagged with color-coded `HSK 1`–`4` badges.
- **Clean 4-Field Note Structure:** Every entry displays **Chinese Characters (ตัวอักษรจีน)**, **Pinyin (พินอิน)**, **Part of Speech (ชนิดของคำ)**, and **Thai Definition (ความหมายภาษาไทย)**.
- **One-Click Obsidian Export:**
  - **Combined `.md`:** Download all currently selected HSK levels as a single Markdown file.
  - **Separate `.zip` Vault:** Export individual `.md` files per vocabulary item with `[[Character]]` wikilinks ready to drop into an Obsidian vault.

### Project Structure
```text
.
├── index.html      # Complete standalone web application (HTML + Tailwind + D3.js + JSZip)
├── README.md       # Bilingual documentation (English / Thai)
└── .gitignore      # Standard Git ignore rules
