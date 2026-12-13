
# HSK 3.0 Level 4 — Obsidian Graph & Vault Explorer

เว็บแอปพลิเคชันสำหรับสำรวจคำศัพท์ **HSK 3.0 ระดับ 4** ทั้งหมด (พร้อมความหมายภาษาไทย พินอิน ชนิดของคำ) ในรูปแบบ **Interactive Knowledge Graph** สไตล์ Obsidian ที่เชื่อมโยงคำศัพท์เข้าด้วยกันตามตัวอักษรจีนร่วมกัน (Character-based Linking) รวมถึงรองรับการส่งออกไฟล์ Markdown เพื่อนำไปใช้งานต่อในแอป Obsidian ได้ทันที

Interactive Obsidian-style knowledge graph and vocabulary explorer for HSK 3.0 Level 4 (1,000 entries) with Thai translations, character-based linking, and one-click Markdown/.zip vault export.

## ฟีเจอร์หลัก

- **Interactive Obsidian-Style Graph View:** แสดงความสัมพันธ์ของคำศัพท์แบบกราฟเครือข่าย สามารถลาก ซูม เปิด/ปิดพินอินบนโหนด และสลับดูระหว่าง *กราฟเฉพาะคำ (Local Graph)* กับ *กราฟรวม* ได้
- **Character Hubs (หมวดผสมคำตามรากศัพท์):** รวบรวมตัวอักษรจีนรากศัพท์ที่นำไปผสมคำได้ (เช่น `爱`, `心`, `发`, `情`) พร้อมแสดงคำผสมทั้งหมดที่เกิดจากตัวอักษรนั้น
- **Search & Filter:** ค้นหาคำศัพท์ได้ทั้งจากตัวอักษรจีน พินอิน ความหมายภาษาไทย กรองตามประเภทคำ (รากศัพท์ / คำเดี่ยว / คำผสม) และหมวดตัวอักษรพินอิน A–Z
- **Obsidian Export:**
  - **รวม `.md`:** ดาวน์โหลดคำศัพท์ทั้งหมดรวมในไฟล์ Markdown ไฟล์เดียว
  - **โหลด Vault (`.zip`):** ดาวน์โหลดไฟล์ `.md` แยกคำละ 1 ไฟล์ พร้อมลิงก์ `[[อักษรจีน]]` สำหรับแตกไฟล์ลงใน Obsidian Vault เพื่อเปิดดู Graph View ได้ทันที

## โครงสร้างไฟล์

```text
.
├── index.html      # ไฟล์เว็บแอปหลัก (รวม HTML, Tailwind CSS, D3.js, JSZip และฐานข้อมูลคำศัพท์)
├── README.md       # เอกสารแนะนำการใช้งานโปรเจกต์
└── .gitignore      # รายการไฟล์ที่ยกเว้นการติดตามบน Git
```

## วิธีใช้งานและ Deploy

### 1. รันบนเครื่อง (Local)
ไม่จำเป็นต้องติดตั้ง Node.js หรือ Build Tool ใดๆ สามารถดับเบิลคลิกเปิดไฟล์ `index.html` บนเบราว์เซอร์ได้ทันที หรือรันผ่าน Local Server:

```bash
# ตัวอย่างการใช้ Python HTTP Server
python3 -m http.server 8000
```
จากนั้นเปิดเบราว์เซอร์ไปที่ `http://localhost:8000`

### 2. การนำขึ้น GitHub และเปิดใช้งาน GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit: HSK4 Obsidian Graph & Vault Explorer"
git branch -M main
git remote add origin <URL_ของ_Repository_ของคุณ>
git push -u origin main
```

หากต้องการเปิดให้ใช้งานออนไลน์ฟรีผ่าน **GitHub Pages**:
1. ไปที่แท็บ **Settings** ของ Repository บน GitHub
2. เลือกเมนู **Pages** ด้านซ้าย
3. ตรงหัวข้อ **Build and deployment > Branch** เลือก `main` และโฟลเดอร์ `/ (root)` แล้วกด **Save**

## เทคโนโลยีที่ใช้

- **HTML5 & Vanilla JavaScript**
- **Tailwind CSS** (CDN) — สำหรับตกแต่ง UI สไตล์ Dark Minimal
- **D3.js (v7)** — สำหรับจำลองกราฟเครือข่าย Force-Directed Graph
- **JSZip** — สำหรับสร้างและบีบอัดไฟล์ `.md` เป็น `.zip` ฝั่ง Client
