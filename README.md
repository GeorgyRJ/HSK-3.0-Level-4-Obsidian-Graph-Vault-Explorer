# HSK 3.0 (Levels 1–4) — Obsidian Graph & Character Hub Explorer
**คลังคำศัพท์จีน HSK 3.0 ระดับ 1–4 Obsidian Graph พร้อมหมวดผสมคำตามรากศัพท์และคำแปลภาษาไทย**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-22c55e?style=flat-square)](https://georgyrj.github.io/HSK-3.0-Levels-1-4-Obsidian-Graph-Character-Hub-Explorer/)
[![Vocabulary](https://img.shields.io/badge/HSK%203.0-Levels%201--4%20(2%2C000%20Words)-38bdf8?style=flat-square)](#-complete-hsk-30-levels-14-coverage-2000-entries)
[![Obsidian Export](https://img.shields.io/badge/Export-.md%20%2F%20.zip%20Vault-a855f7?style=flat-square)](#-one-click-obsidian-export)
[![License: MIT](https://img.shields.io/badge/License-MIT-facc15?style=flat-square)](LICENSE)

- **GitHub Repository:** https://github.com/GeorgyRJ/HSK-3.0-Levels-1-4-Obsidian-Graph-Character-Hub-Explorer
- **Live Demo (GitHub Pages):** https://georgyrj.github.io/HSK-3.0-Levels-1-4-Obsidian-Graph-Character-Hub-Explorer/

[English](#english) | [ภาษาไทย](#ภาษาไทย)

![HSK 3.0 Obsidian Graph View Preview](assets/preview-graph.png)

---

## English

An interactive, Dark Minimal vocabulary explorer and knowledge graph for **HSK 3.0 Levels 1–4 (2,000 entries total)** with Thai translations. Inspired by Obsidian's Graph View, it links Chinese words that share the same characters so learners can visually explore character roots and word families—and export the filtered vocabulary directly as Markdown notes for Obsidian.

### Visual Walkthrough

| Character Hubs (`หมวดผสมคำ`) | Pinyin Toggle (`พินอิน: เปิด / ปิด`) |
| :---: | :---: |
| ![Character Hubs View](assets/preview-hubs.png) | ![Pinyin Toggle View](assets/preview-pinyin-toggle.png) |
| Groups compound words under shared root characters with color-coded `HSK 1`–`4` level badges. | Hide or show Pinyin across the graph, lists, hubs, table, and note inspector for active recall. |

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
- **Thai / English Interface (`ภาษา: ไทย` / `Lang: EN`):** Switch the whole UI, part-of-speech labels, definitions, and Obsidian exports between Thai and English. Your choice is remembered.
- **Smarter Search:** Search by Chinese, Thai, or English, and type pinyin without tone marks (e.g. `dianhua` finds 电话 *diàn huà*).
- **Character Hubs View (`หมวดผสมคำ`):** Groups every root character with all compound words formed from it, tagged with color-coded `HSK 1`–`4` badges.
- **Clean 4-Field Note Structure:** Every entry displays **Chinese Characters (ตัวอักษรจีน)**, **Pinyin (พินอิน)**, **Part of Speech (ชนิดของคำ)**, and **Thai Definition (ความหมายภาษาไทย)**.
- **One-Click Obsidian Export:**
  - **Combined `.md`:** Download all currently selected HSK levels as a single Markdown file.
  - **Separate `.zip` Vault:** Export individual `.md` files per vocabulary item with `[[Character]]` wikilinks ready to drop into an Obsidian vault.

### Quick Answers (FAQ)
- **How are Chinese words connected in the graph?** Words are linked whenever they share constituent Chinese characters (`[[Character]]`), making it easy to spot word families and root characters across HSK levels.
- **Can I hide Pinyin while studying?** Yes. Toggle **พินอิน: เปิด / ปิด** in the toolbar or graph bar to hide Pinyin across the interface for active recall practice.
- **How do I move vocabulary into Obsidian?** Select your desired HSK levels, click **แยก .zip**, extract the `.md` notes, and place them inside your Obsidian vault.

### Project Structure
- `index.html` — Complete standalone web application (HTML + Tailwind + D3.js + JSZip)
- `sw.js` — Service worker for offline use when served over HTTPS (e.g. GitHub Pages)
- `README.md` — Bilingual documentation (English / Thai)
- `LICENSE` — MIT License
- `.gitignore` — Standard Git ignore rules
- `assets/` — Preview screenshots (`preview-graph.png`, `preview-hubs.png`, `preview-pinyin-toggle.png`)

### How to Use
1. **Run Locally:** Open `index.html` directly in any modern web browser (no build step or server required).
2. **Deploy via GitHub Pages:** Upload the project files to `https://github.com/GeorgyRJ/HSK-3.0-Levels-1-4-Obsidian-Graph-Character-Hub-Explorer`, then go to **Settings → Pages** and select the `main` branch.
3. **Import into Obsidian:** Click **แยก .zip** in the top-right corner, extract the downloaded folder, and open it as a vault (or copy the folder into an existing Obsidian vault).

### Data Sources & Credits
- **Vocabulary Standard:** Aligned with the official **HSK 3.0 (International Chinese Language Education Chinese Proficiency Grading Standards)** word lists for Levels 1–4 (300 + 200 + 500 + 1,000 entries), referenced from HanziStroke HSK 3.0 vocabulary lists.
- **Curation & Localization:** Thai definitions, part-of-speech classifications, and character-root graph relationships were curated and structured specifically for Thai learners of Mandarin Chinese.
- **English Definitions:** Derived from [CC-CEDICT](https://cc-cedict.org/wiki/) (© MDBG and contributors, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)), shortened and edited to match this HSK list. The English definition data (`EN_DEFS` in `index.html`) is shared under CC BY-SA 4.0; the rest of the code remains MIT.

If this graph explorer or Obsidian export workflow helps your Chinese study, consider giving the repository a ⭐ **Star** or opening an **Issue** with vocabulary or feature suggestions!

---

## ภาษาไทย

เว็บแอปพลิเคชันสำรวจคำศัพท์จีน **HSK 3.0 ระดับ 1–4 (รวมทั้งหมด 2,000 รายการ)** พร้อมคำแปลภาษาไทย ออกแบบในสไตล์ **Dark Minimal** โดยได้แรงบันดาลใจจาก **Graph View ของ Obsidian** ช่วยเชื่อมโยงคำศัพท์ที่ใช้อักษรจีนร่วมกันให้เห็นภาพการแตกคำจากรากศัพท์อย่างเป็นระบบ และสามารถส่งออกเป็นไฟล์ Markdown (`.md` / `.zip`) เพื่อนำไปใช้งานต่อใน Obsidian ได้ทันที

### ภาพตัวอย่างฟีเจอร์

| หน้าหมวดผสมคำ (`Character Hubs`) | ปุ่มเปิด–ปิดพินอิน (`พินอิน: เปิด / ปิด`) |
| :---: | :---: |
| ![หน้าหมวดผสมคำ](assets/preview-hubs.png) | ![ปุ่มเปิด-ปิดพินอิน](assets/preview-pinyin-toggle.png) |
| รวมคำผสมภายใต้ตัวอักษรรากศัพท์ พร้อมป้ายสีแยกชั้น `HSK 1`–`4` กำกับในแต่ละคำ | ซ่อนหรือแสดงพินอินทั้งบนกราฟ รายการ หมวดผสมคำ ตาราง และหน้าบันทึก เพื่อใช้ฝึกจำคำศัพท์ |

### ฟีเจอร์หลัก
- **รวมคำศัพท์ HSK 3.0 ระดับ 1–4 ครบทั้ง 2,000 รายการ:**
  - 🔴 **HSK 1** (สีแดง): 300 รายการ
  - 🟡 **HSK 2** (สีเหลือง): 200 รายการ
  - 🟠 **HSK 3** (สีส้ม): 500 รายการ
  - 🟢 **HSK 4** (สีเขียว): 1,000 รายการ
- **เปิด–ปิดผสมระดับชั้นได้อิสระ:** เลือกเปิดดูทีละระดับ (`HSK 1`–`4`) หรือเปิดผสมข้ามระดับ (เช่น `HSK 1 + 2` หรือเปิดพร้อมกัน `HSK 1–4`) เพื่อดูพัฒนาการของคำศัพท์จากพื้นฐานไปสู่ระดับสูง
- **กราฟเครือข่ายแบบเสถียร (Stable Force Graph):**
  - โยงเส้นเชื่อมคำศัพท์อัตโนมัติตามอักษรจีนที่ใช้ร่วมกัน (`Character-based`)
  - ปรับขอบเขตการแสดงผลได้ 4 โหมด: **สมดุล (เสถียร)**, **เฉพาะรากศัพท์**, **รอบคำที่เลือก**, และ **ทั้งหมด**
  - **ปุ่มปิด–เปิดพินอิน (`พินอิน: เปิด / ปิด`):** ซ่อนพินอินทั้งในวงกลมกราฟ รายการด้านซ้าย หมวดผสมคำ ตาราง และหน้าบันทึก (พร้อมปุ่มกดเฉลย) เพื่อใช้ฝึกจำตัวอักษรจีน
- **สลับภาษาไทย / อังกฤษ (`ภาษา: ไทย` / `Lang: EN`):** เปลี่ยนทั้งหน้าเว็บ ชนิดของคำ ความหมาย และไฟล์ที่ส่งออกไป Obsidian เป็นภาษาไทยหรืออังกฤษ ระบบจำภาษาที่เลือกไว้ให้
- **ค้นหาฉลาดขึ้น:** ค้นได้ทั้งภาษาจีน ไทย และอังกฤษ พิมพ์พินอินไม่ต้องใส่วรรณยุกต์ก็เจอ (เช่น `dianhua` เจอ 电话 *diàn huà*)
- **หน้าหมวดผสมคำตามรากศัพท์ (`Character Hubs`):** รวมตัวอักษรรากศัพท์ทุกตัวพร้อมรายการคำผสมทั้งหมด แยกสีป้ายระดับ `HSK 1`–`4` กำกับชัดเจนในแต่ละคำ
- **โครงสร้างโน้ต 4 หัวข้อกระชับชัดเจน:** แสดงเฉพาะ **ตัวอักษรจีน**, **พินอิน**, **ชนิดของคำ**, และ **ความหมายภาษาไทย**
- **ส่งออกไฟล์สำหรับ Obsidian ได้ในคลิกเดียว:**
  - **รวม `.md`:** ดาวน์โหลดคำศัพท์ตามระดับที่เลือกไว้รวมเป็นไฟล์ Markdown เดียว
  - **แยก `.zip`:** ดาวน์โหลดไฟล์ `.md` แยกคำละ 1 ไฟล์ พร้อมลิงก์เชื่อมโยง `[[อักษรจีน]]` สำหรับนำไปเปิดใน Obsidian Graph View ได้ทันที

### คำถามที่พบบ่อย (FAQ)
- **กราฟเชื่อมคำศัพท์เข้าหากันด้วยหลักการอะไร?** เชื่อมคำที่มีอักษรจีนร่วมกัน (`[[อักษรจีน]]`) ทำให้เห็นความสัมพันธ์ของรากศัพท์และคำผสมข้ามระดับ HSK ได้ชัดเจน
- **ซ่อนพินอินเพื่อฝึกทวนคำศัพท์ได้ไหม?** ได้ครับ กดปุ่ม **พินอิน: เปิด / ปิด** ที่แถบด้านบนหรือมุมซ้ายล่างของกราฟเพื่อซ่อนพินอินทั่วทั้งหน้าจอ
- **นำคำศัพท์ไปเปิดทำกราฟใน Obsidian ยังไง?** เลือกระดับ HSK ที่ต้องการ กด **แยก .zip** แตกไฟล์ `.md` แล้วนำไปวางใน Vault ของ Obsidian ได้เลย

### โครงสร้างไฟล์ในโปรเจกต์
- `index.html` — ไฟล์เว็บแอปหลัก (รวมโค้ด HTML, Tailwind CSS, D3.js และ JSZip ไว้ในไฟล์เดียว)
- `sw.js` — Service Worker สำหรับใช้งานแบบออฟไลน์ เมื่อเปิดผ่าน HTTPS (เช่น GitHub Pages)
- `README.md` — คู่มือโปรเจกต์สองภาษา (อังกฤษ / ไทย)
- `LICENSE` — สัญญาอนุญาตแบบ MIT License
- `.gitignore` — ไฟล์ตั้งค่าการละเว้นไฟล์ของ Git
- `assets/` — โฟลเดอร์เก็บรูปตัวอย่างหน้าจอ (`preview-graph.png`, `preview-hubs.png`, `preview-pinyin-toggle.png`)

### วิธีใช้งานและนำขึ้น GitHub
1. **เปิดใช้งานบนเครื่อง:** ดับเบิลคลิกเปิดไฟล์ `index.html` บนเบราว์เซอร์ได้ทันทีโดยไม่ต้องติดตั้งโปรแกรมเสริม
2. **อัปโหลดขึ้น GitHub Pages:** อัปโหลดไฟล์ทั้งหมดขึ้น Repository `https://github.com/GeorgyRJ/HSK-3.0-Levels-1-4-Obsidian-Graph-Character-Hub-Explorer` จากนั้นไปที่ **Settings → Pages** เลือก Branch `main` แล้วกด Save เพื่อเปิดใช้งานเป็นหน้าเว็บออนไลน์
3. **นำเข้าสู่ Obsidian:** กดปุ่ม **แยก .zip** มุมขวาบนของเว็บ แตกไฟล์ที่ดาวน์โหลดมา แล้วนำไปวางในโฟลเดอร์ Vault ของ Obsidian ได้เลย

### แหล่งที่มาของข้อมูล (Data Sources & Credits)
- **มาตรฐานรายการคำศัพท์:** อ้างอิงรายการคำศัพท์มาตรฐาน **HSK 3.0** ระดับ 1–4 (300 + 200 + 500 + 1,000 รายการ รวม 2,000 รายการ) จากชุดข้อมูลคำศัพท์ HSK 3.0 ของ HanziStroke
- **การเรียบเรียงและจัดโครงสร้าง:** คำแปลภาษาไทย การจำแนกชนิดของคำ และการเชื่อมโยงเครือข่ายรากศัพท์ได้รับการเรียบเรียงและจัดโครงสร้างขึ้นเพื่อผู้เรียนภาษาจีนชาวไทยโดยเฉพาะ
- **ความหมายภาษาอังกฤษ:** อ้างอิงและปรับย่อจาก [CC-CEDICT](https://cc-cedict.org/wiki/) (© MDBG และผู้ร่วมพัฒนา, สัญญาอนุญาต [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)) ข้อมูลส่วนนี้ (`EN_DEFS` ใน `index.html`) เผยแพร่ภายใต้ CC BY-SA 4.0 ส่วนโค้ดที่เหลือยังคงเป็น MIT

ถ้าเว็บนี้หรือไฟล์ Export สำหรับ Obsidian ช่วยให้การเรียนภาษาจีนง่ายขึ้น ฝากกด ⭐ **Star** ให้ Repo นี้เป็นกำลังใจ หรือเปิด **Issue** แนะนำคำศัพท์และฟีเจอร์เพิ่มเติมได้เลย
