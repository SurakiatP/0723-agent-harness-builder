# Brief สำหรับ sub agent: component แก้วและ motion จากคลัง Liquid Glass

ฉบับ 9 ธ.ค. 2569 ต่อจาก DDR-07 ใน `docs/design/design-rationale.md`

## ไฟล์ที่แก้

`docs/design/prototype/index.html` เท่านั้น ไฟล์เดียว มี CSS ใน `<style>` ก้อนเดียวและ JS ใน `<script>` ก้อนสุดท้าย (IIFE เดียว) ห้ามเพิ่ม library หรือไฟล์ใหม่

## ห้ามเปลี่ยน

- logic, ข้อมูลสมมติ, id, role, aria-*, ข้อความภาษาไทยทุกคำ, ลำดับ tab และพฤติกรรมแป้นพิมพ์
- sidebar, แผงขวา (`.insp`), การ์ด, ตาราง, ฟอร์มในกล่อง dialog และปุ่มหลัก ยังทึบเหมือนเดิม กระจกอยู่ได้เฉพาะชั้นที่ลอยหรือเป็นตัวควบคุม
- ห้ามใช้สีไล่ชมพูม่วงหรือสีใหม่ ใช้ token เดิม (`--surface`, `--ink`, `--paper`, `--rule`, `--rule-strong`, `--signal`, `--signal-tint`, `--sunk`) และ `light-dark()`

## วัสดุกลาง

แถบ `.cv-bar` และ `.tb` มีกระจกแล้ว (ค้น `DDR-07` ใน CSS) ให้ย้ายค่าออกมาเป็น custom property ชุดเดียวบน `:root` แล้วใช้ซ้ำ:

- `--glass-bg`: `color-mix(in oklab,var(--surface) 72%,transparent)` (ชั้นที่มีข้อความยาว เช่นเมนูและ palette ใช้ 86%)
- `--glass-blur`: `blur(9px) saturate(1.6)`
- `--glass-rim`: ขอบบนสว่างหนึ่งเส้นและขอบล่างมืดหนึ่งเส้นด้วย inset box-shadow ตามของเดิม
- `--glass-lift`: เงาบาง `0 8px 22px -12px rgb(0 0 0/.5)`
- แสงสะท้อนตามเคอร์เซอร์ (`--lx`, `--ly`) ใช้ handler pointermove เดิมที่ตั้งค่าให้ `.cv-bar,.tb` เพิ่ม selector ของ component ใหม่ในรายการนั้น ห้ามเพิ่ม listener ใหม่

## งานที่ทำ

| # | Component ในต้นแบบ | อ้างอิงในคลัง | สิ่งที่ทำ |
|---|---|---|---|
| 1 | pill ของ tab ที่เลื่อน (`.t-tabs` / `.t-tabs-pill` มี 5 ชุด) | Liquid Glass Camera Toolbar, tab icon bar design | pill เป็นเลนส์แก้ว: พื้น `--glass-bg` ขอบ rim และ backdrop blur ตัวอักษรของ tab ที่เลือกยังเข้มพอ (ตรวจ contrast) motion แบบของเหลว: ระหว่างเลื่อน pill ยืดตามแนวนอน (scaleX สูงสุดประมาณ 1.15 ตามระยะทาง) แล้วหดกลับพร้อมเด้งเล็กน้อย ใช้ `--ease-bounce` และ `--duration-fast` จาก token ที่มีอยู่ |
| 2 | switch ฝนตัวอักษร (`.t-toggle`, `#rainT`) | Liquid Glass Switch, Liquid Glass Mode: On | ระหว่างกด (`:active`) และขณะเลื่อน thumb ขยายประมาณ 1.25 เท่าและกลายเป็นเลนส์โปร่งที่เห็นราง เมื่อปล่อยหดกลับเป็น thumb ทึบพร้อมเด้ง สีเปิดใช้ `--signal` เดิม |
| 3 | เมนูสร้าง (`#newMenu`, `.t-dropdown`) | pink-menu | พื้นเมนูเป็นกระจก 86% เปิดจากปุ่มที่กดตาม `data-origin` เดิม แถวที่ชี้หรือ focus มีแถบไฮไลต์ที่เลื่อนตามแถว (ทำด้วยองค์ประกอบเดียวที่ย้ายตำแหน่ง ไม่ใช่พื้นหลังแยกต่อแถว) |
| 4 | คำสั่งด่วน (`#cmdk`) | Search-Panel | กล่องเป็นกระจก 86% แถวที่เลือก (`aria-selected=true`) ใช้แถบไฮไลต์แบบเดียวกับข้อ 3 ที่เลื่อนตามลูกศรขึ้นลง เปิดด้วย scale 0.96 ไป 1 และ blur 2px ไป 0 ใน `--duration-fast` |
| 5 | ฉากหลังของ dialog (`dialog::backdrop`) | Liquid Glass UI Modal Window | ฉากหลังเบลอแอปด้านหลัง `backdrop-filter: blur(6px)` คงความมืดเดิม ตัวกล่อง `#dlg` ยังทึบเพราะเป็นฟอร์ม |

## Prompt จากคลังที่ใช้เป็นที่มาของหน้าตา

prompt เหล่านี้เขียนไว้สำหรับสร้างภาพนิ่ง ใช้เป็นคำบรรยายวัสดุเท่านั้น ห้ามนำสีชมพูม่วงหรือฉากหลังภาพถ่ายมาใช้

- tab icon bar design: "rounded tab icon bar, frosted glass aesthetic, soft lighting, subtle blue and white color palette, minimalistic composition, clean and modern mood, focus on usability and clarity"
- Liquid Glass Mode: On: "frosted glass toggle switch, liquid glass aesthetic, glossy and transparent materials, soft lighting, vibrant green accent, minimalist composition, subtle depth"
- Search-Panel: "search panel, glassmorphism aesthetic with frosted glass elements, soft lighting, muted color palette featuring soft neutrals and subtle gradients, layered composition with depth and translucency, modern and minimalistic"
- pink-menu: "frosted glass panels, soft glossy highlights, smooth rounded corners, layered depth with subtle shadows" (ไม่ใช้ส่วน "vibrant pink and purple gradient")
- negative ที่ทุก prompt ใช้ร่วมกัน: "low contrast, harsh shadows, cluttered layout"

## การเข้าถึงและการถอย

- `@media (prefers-reduced-motion: reduce)`: ไม่ยืด ไม่เด้ง ไม่เบลอตอนเปิด เปลี่ยนตำแหน่งทันที
- `@media (prefers-reduced-transparency: reduce), (prefers-contrast: more), (forced-colors: active)`: ทุกชิ้นในงานนี้กลับเป็นพื้นทึบ `var(--surface)` ไม่มี backdrop-filter
- focus ที่มองเห็นได้ของเดิมต้องยังอยู่ ข้อความบนกระจกต้องผ่าน WCAG 2.2 AA (4.5:1) ทั้งธีมมืดและสว่าง
- ทุกอย่างต้องใช้ได้ที่ความกว้าง 320 px โดยไม่มีการเลื่อนแนวนอน

## การตรวจก่อนส่ง

1. ดึง `<script>` ก้อนสุดท้ายออกเป็นไฟล์ชั่วคราวแล้ว `node --check`
2. รายงานสั้น ๆ ว่าแก้ selector ใดบ้าง และสิ่งที่ทำไม่ได้หรือข้ามไปพร้อมเหตุผล
