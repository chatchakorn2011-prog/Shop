# EarthComputer — Landing Page

เว็บไซต์ Landing Page แบบ Single Page สำหรับร้าน **EarthComputer** ร้านจำหน่ายอุปกรณ์คอมพิวเตอร์และเกมมิ่งครบวงจร

> แรงทุกสเปก พร้อมทุกการใช้งาน

## ภาพรวมโปรเจกต์

เว็บไซต์นี้พัฒนาด้วย **HTML5 + CSS3 + Vanilla JavaScript ล้วน** ไม่พึ่งพา Framework ใด ๆ ทั้งหมดอยู่ใน**ไฟล์เดียว** (`index.html`) เปิดใช้งานได้ทันทีโดยไม่ต้องติดตั้งหรือ build อะไรเพิ่มเติม

- ไม่ใช้ Database
- ไม่ใช้ LocalStorage
- ไม่ใช้ Backend / Server
- ข้อมูลสินค้าทั้งหมดถูกกำหนดไว้ใน JavaScript array ภายในไฟล์ (`productData`)

## วิธีใช้งาน

1. ดาวน์โหลดไฟล์ `index.html`
2. ดับเบิลคลิกเพื่อเปิดด้วยเว็บเบราว์เซอร์ (Chrome, Edge, Firefox ฯลฯ) ได้ทันที
3. ไม่ต้องใช้ Local Server หรือคำสั่งติดตั้งใด ๆ

```
📁 EarthComputer/
 ├── index.html   ← ไฟล์เว็บไซต์ทั้งหมด (HTML + CSS + JS ในไฟล์เดียว)
 └── README.md    ← เอกสารอธิบายโปรเจกต์นี้
```

## โครงสร้างหน้าเว็บ (Sections)

| ลำดับ | Section | รายละเอียด |
|---|---|---|
| 1 | **Navbar** | เมนู หน้าแรก / สินค้า / เกี่ยวกับเรา / ติดต่อ พร้อม Glass effect และรองรับมือถือ (Hamburger menu) |
| 2 | **Hero** | โลโก้ ชื่อร้าน สโลแกน คำอธิบายสั้น ปุ่ม "ดูสินค้า" และ Banner |
| 3 | **About** | คำอธิบายร้านและจุดเด่นของบริการ |
| 4 | **Products** | แสดงสินค้าเป็น Card แบบ Grid Responsive พร้อมปุ่ม Filter ตามหมวดหมู่ |
| 5 | **Contact** | ช่องทางติดต่อ Facebook, LINE, โทรศัพท์ และ Google Map |
| 6 | **Footer** | สรุปข้อมูลร้าน เมนูลัด หมวดหมู่สินค้า และ Copyright |

## หมวดหมู่สินค้า (4 หมวด)

1. อุปกรณ์ประกอบคอมพิวเตอร์
2. เก้าอี้
3. จอคอมพิวเตอร์
4. หูฟัง

## ฟีเจอร์หลัก

- **Filter สินค้าตามหมวดหมู่** — คลิกปุ่มหมวดหมู่เพื่อกรองสินค้าแบบเรียลไทม์ (ไม่โหลดหน้าใหม่)
- **Responsive Design** — รองรับ Desktop / Tablet / Mobile เต็มรูปแบบ
- **Smooth Scroll** — เลื่อนหน้าเว็บไปยัง Section ต่าง ๆ อย่างนุ่มนวลผ่านเมนู
- **Scroll Reveal Animation** — องค์ประกอบต่าง ๆ จะ fade-in เมื่อเลื่อนหน้าจอมาถึง (ใช้ Intersection Observer)
- **Hover Effect** — การ์ดสินค้า ปุ่ม และเมนูมี effect ตอน hover
- **Glass Effect** — Navbar และการ์ดบางส่วนใช้ backdrop-blur ให้ดูทันสมัย
- **ปุ่มกลับด้านบน (Back to Top)** — ปรากฏเมื่อเลื่อนหน้าจอลงมาระดับหนึ่ง
- **ปุ่มสั่งซื้อ** — คลิกแล้วแสดง Toast แจ้งเตือน จากนั้นพาไปยัง LINE ของร้านโดยอัตโนมัติ
- **Active Menu Highlight** — เมนูด้านบนจะไฮไลต์ตาม Section ที่กำลังดูอยู่

## การปรับแต่งข้อมูล

ทุกอย่างสามารถแก้ไขได้จากไฟล์ `index.html` ไฟล์เดียว:

| ต้องการแก้ไข | ตำแหน่งในไฟล์ |
|---|---|
| สีธีม (ม่วง / ฟ้านีออน) | ตัวแปร CSS ในส่วน `:root { ... }` ด้านบนของ `<style>` |
| โลโก้ / Banner | แท็ก `<img>` ในส่วน Navbar และ Hero |
| ข้อมูลติดต่อ (Facebook, LINE, เบอร์โทร, แผนที่) | ส่วน `<section class="contact">` |
| รายการสินค้า | ตัวแปร `productData` ใน `<script>` (เพิ่ม/ลบ/แก้ไข object ในอาเรย์ได้เลย) |
| หมวดหมู่สินค้า / ปุ่ม Filter | ส่วน `<div class="filter-bar">` และ field `category` ใน `productData` |

## ข้อมูลติดต่อร้าน

- **Facebook:** Chatchakorn simkum
- **LINE:** chatchakorn
- **โทรศัพท์:** 063-648-2526

## เทคโนโลยีที่ใช้

- HTML5 (Semantic Markup)
- CSS3 (Custom Properties, Grid, Flexbox, Animation, Media Query)
- Vanilla JavaScript (DOM Manipulation, Intersection Observer API, Event Listener)

## หมายเหตุ

- Google Map ที่แนบมาในเว็บไซต์เป็นการค้นหาทั่วไปเนื่องจากยังไม่ได้รับพิกัด/ลิงก์ตำแหน่งร้านที่แน่นอน สามารถแก้ไขได้ที่ `<iframe>` ในส่วน Contact โดยใส่ลิงก์ Google Maps ของร้านจริง
- โปรเจกต์นี้ไม่มีการเชื่อมต่อระบบชำระเงินหรือระบบตะกร้าสินค้าจริง ปุ่ม "สั่งซื้อ" เป็นการนำผู้ใช้ไปติดต่อผ่าน LINE เท่านั้น
