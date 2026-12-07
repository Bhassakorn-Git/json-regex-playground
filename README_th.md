# JSON & Regex Interactive Playground (เครื่องมือตรวจสอบ JSON และทดสอบ Regex)

<a href="https://bhassakorn-git.github.io/json-regex-playground/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20Playground-238636?style=for-the-badge" alt="Live Demo"></a>

**ภาษา:** [English](README.md) | ภาษาไทย

เครื่องมือสำหรับนักพัฒนาในโทนสี Dark Mode สร้างด้วย **Vanilla JavaScript** และ **Tailwind CSS** ภายในไฟล์ HTML เดียวแบบครบวงจร ออกแบบมาเพื่อช่วยจัดระเบียบข้อมูล JSON ที่ได้จาก API คัดลอก Path ไปใช้งานต่อทันที และทดสอบสูตร Regular Expression (Regex) พร้อมคำอธิบายสัญลักษณ์แบบเรียลไทม์

## ความสามารถหลัก (Features)

### 1. JSON Tree & Path Explorer (ตัวสำรวจโครงสร้าง JSON)
- **ตรวจสอบความถูกต้องแบบเรียลไทม์:** เช็ก Syntax ทันทีที่วางข้อมูล พร้อมแสดงจำนวนโหนด ขนาดไฟล์ (bytes) และข้อความแจ้งจุดที่ผิดพลาด
- **แผนผัง Tree View แบบพับ/กางได้:** คลิกย่อหรือขยาย Object และ Array ทีละชั้น หรือพิมพ์ค้นหาเพื่อกรองเฉพาะ Key/Value ที่ต้องการ
- **คลิกเดียวคัดลอก Path:** คลิกที่ข้อมูลใดๆ ใน Tree เพื่อคัดลอก Path แบบ Dot/Bracket notation (เช่น `portfolio.holdings[0].symbol`) ไปวางในโค้ดได้ทันที
- **เครื่องมือจัดรูปแบบ:** ปุ่ม Prettify (จัดย่อหน้าให้อ่านง่าย), Minify (บีบอัดบรรทัดเดียว), Copy Raw และปุ่มโหลดข้อมูลตัวอย่าง

### 2. Regex Live Tester & Token Explainer (ตัวทดสอบและแปลความหมาย Regex)
- **ไฮไลต์คำที่ตรงเงื่อนไขแบบสดๆ:** แสดงแถบสีสลับกันบนข้อความที่จับได้ พร้อมแยกแสดงรายการ Match และ Captured Groups (`$1`, `$2`, ...)
- **แปลความหมายทีละสัญลักษณ์:** แยกย่อยสูตร Regex (เช่น `\d`, `\w`, ตัวกำหนดจำนวน, Character Class) เป็นคำอธิบายที่เข้าใจง่ายอัตโนมัติ
- **ชุดตัวอย่างสำเร็จรูปและ Flags:** มีปุ่มทดสอบด่วนสำหรับ Email, เบอร์โทรศัพท์ไทย, URL, วันที่แบบ ISO และรหัสสี Hex พร้อมตัวเลือก `g`, `i`, `m`

## โครงสร้างการทำงานของโค้ด (Code Architecture)

โค้ด JavaScript ในไฟล์ `json_regex_playground.html` แบ่งออกเป็น 7 ส่วนชัดเจน พร้อมคอมเมนต์กำกับในแต่ละส่วน:
1. **Sample Data & Presets** (`SAMPLE_JSON`, `REGEX_PRESETS`) — ข้อมูลตัวอย่างและชุด Regex สำเร็จรูป
2. **Application State & DOM References** — ตัวแปรเก็บสถานะและการอ้างอิง Element บนหน้าเว็บ
3. **UI Utilities** (`showToast`, `copyText`, `escapeHtml`) — ระบบแจ้งเตือน คัดลอกข้อความ และป้องกัน XSS
4. **Tab Switcher** (`switchTab`) — ระบบสลับโหมดระหว่าง JSON Explorer และ Regex Tester
5. **JSON Explorer Engine** (`countNodes`, `formatPathSegment`, `renderTreeNode`, `updateJsonView`) — ส่วนแปลง JSON และวาด Tree View
6. **Regex Live Tester & Token Explainer** (`TOKEN_DICTIONARY`, `explainRegex`, `updateRegexView`) — ส่วนจับคู่ Regex และแปลสัญลักษณ์
7. **App Initialization** — การกำหนดค่าเริ่มต้นเมื่อเปิดหน้าเว็บ

## โครงสร้างไฟล์ในโปรเจกต์

```text
json-regex-playground/
├── json_regex_playground.html   # เว็บแอปพลิเคชันแบบไฟล์เดียวจบ
├── README.md                    # เอกสารประกอบภาษาอังกฤษ
└── README_TH.md                 # เอกสารประกอบภาษาไทย
```

## วิธีใช้งาน (Getting Started)

1. ดาวน์โหลดหรือ Clone โฟลเดอร์โปรเจกต์นี้ลงในเครื่อง
2. ดับเบิลคลิกเปิดไฟล์ `json_regex_playground.html` ด้วยเว็บเบราว์เซอร์ใดก็ได้ (Chrome, Edge, Safari, Firefox) โดยไม่ต้องติดตั้ง Node.js หรือรันเซิร์ฟเวอร์เพิ่มเติม

## เทคโนโลยีที่ใช้ (Tech Stack)

- **HTML5 & Vanilla JavaScript (ES6+)**
- **Tailwind CSS** (เรียกผ่าน CDN)
- **GitHub-Dark UI Palette** (`#0d1117` / `#161b22` / `#58a6ff`)
