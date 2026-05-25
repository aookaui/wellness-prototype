# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## ข้อกำหนดในการทำงานกับโปรเจกต์นี้

- ในไฟล์นี้จะเป็นการทำ Prototype Wireframe โดยใช้ภาษา HTML, CSS, JS เป็นหลัก
- เราจะทำงานด้วยกันโดยแก้ไขหน้าที่เราบอก **ห้ามไปแก้ส่วนอื่นเด็ดขาด** ถ้าไม่ได้มีการบอกให้ไปแก้ ถ้าไม่มั่นใจให้ถามกลับมาก่อนเสมอ
- **ทุกๆ ครั้งที่ทำการดีไซน์ต้องมาอ่านที่เอกสาร CLAUDE.md นี้ทุกครั้ง**
- การทำ UI ต้องให้กดได้เสมอ ลิงก์ไปยังหน้าที่เกี่ยวข้องได้ กดได้ทุกอัน ไม่เอาแค่กดได้เฉยๆ
- การออกแบบ Prototype นี้ เราจะอ้างอิงการทำงาน โครงสร้าง UI และประสบการณ์การใช้งานจากเว็บไซต์ **agoda.com** เป็นหลักเลย แต่สีจะใช้สีที่มีอยู่ใน `/Users/supansach/Desktop/wellness/Wellness_Platform_Prototype.html` เท่านั้น

---

## Repository ภาพรวม

ไฟล์ในโปรเจกต์มีแค่ 2 ไฟล์:

| ไฟล์ | คำอธิบาย |
|---|---|
| `Wellness_Platform_Prototype.html` | **ไฟล์เดียวที่มีโค้ดทั้งหมด** — HTML + CSS + JS inline · ~17,943 บรรทัด · ~1 MB |
| `SPEC.md` | เอกสารสรุปสถาปัตยกรรม · pages · modals · design tokens · JS architecture (อ่านก่อนทำงานใหญ่) |

**ไม่มี build step / dependency / package manager** — เปิด HTML ใน browser ได้ตรงๆ

### การ preview
```bash
open /Users/supansach/Desktop/wellness/Wellness_Platform_Prototype.html
```
หรือลากไฟล์เข้า browser ก็ได้ — ไม่ต้องมี local server

---

## โครงสร้างไฟล์ & Pattern การเปลี่ยนหน้า

ไฟล์หลักคือ `Wellness_Platform_Prototype.html` (single-file: HTML + CSS + JS inline) — **ทุกหน้าอยู่ในไฟล์เดียว** ไม่มี route จริง ใช้วิธี toggle class `.active` บน `<section class="page">`

### หน้าที่มีอยู่ตอนนี้
| `data-page` | หน้า | บรรทัด |
|---|---|---|
| `home` | หน้าแรก (browse + filter) | 4836 |
| `partner` | รายละเอียด Partner | 4939 |
| `booking` | จองรอบ + เลือก tier (Agoda-style) | 5540 |
| `checkout` | กรอกข้อมูล + ชำระเงิน | 5925 |
| `confirmation` | ยืนยันการจอง | 6150 |
| `admin` | Admin Panel | 7412 |
| `portal` | Partner Portal | 8422 |

### กลไก `showPage(name)` (บรรทัด ~12288)
1. อัปเดต `state.page = name`
2. ลบ `.active` จากทุก `.page` แล้วใส่ให้หน้าใหม่
3. `window.scrollTo({ top: 0 })`
4. มี hook พิเศษเฉพาะบางหน้า (เช่น `booking` → `populateBookingSlotDropdown()`, `checkout` → `updateCheckoutTotal()`)

### วิธีเพิ่มหน้าใหม่ (ทำตาม pattern เดิม)
1. เพิ่ม `<section class="page" data-page="ชื่อใหม่"> ... </section>` ก่อน `</main>`
2. เพิ่มลิงก์/ปุ่มที่ใช้ `onclick="showPage('ชื่อใหม่')"` ในที่ที่เกี่ยวข้อง
3. ถ้ามี logic พิเศษ (render data, populate dropdown ฯลฯ) ให้เพิ่ม hook ใน `showPage()`
4. ทุกปุ่ม/ลิงก์ในหน้าใหม่ **ต้องกดได้จริง** ลิงก์ไปยังหน้าที่เกี่ยวข้องได้ทั้งหมด

---

## Design Tokens (สีที่อนุญาตให้ใช้)

นิยามไว้เป็น CSS variables บรรทัด ~10–31 — **ห้ามใช้สี hardcode นอกเหนือจากนี้**

| Token | Value | ใช้กับ |
|---|---|---|
| `--primary` | `#0e7c5e` | สี brand หลัก (เขียวเข้ม) |
| `--primary-dark` | `#0a5e47` | hover / headers |
| `--primary-light` | `#e7f4ef` | background pill / banner |
| `--coral` | `#ff6b4a` | CTA หลัก / badge เน้น |
| `--coral-dark` | `#e85a3a` | hover CTA |
| `--gold` | `#d4a554` | award / review reward |
| `--sky` | `#5dade2` | info accent |
| `--bg` | `#faf9f6` | พื้นหลังหน้าเว็บ |
| `--text` / `--text-soft` / `--muted` | `#1a2e2a` / `#3d4f4a` / `#6b7a76` | ลำดับชั้นตัวอักษร |

**Radius**: `12px` (default) · `20px` (large) · `999px` (pill)
**Shadow tiers**: `--shadow-sm` · `--shadow` · `--shadow-lg`
**Font**: Inter (Latin) + Sarabun (Thai) — load จาก Google Fonts

---

## JavaScript Conventions

### Global state objects
- `state` (~บรรทัด 11415) — guest-facing state: `lang`, `province`, `page`, `selectedTier`, `selectedPayment`, `guests`, `selectedDate`, `currency`, `loggedInPartner`
- `admState` (~บรรทัด 13343) — admin store: `partners`, `programs`, `bookings`, `specialists`, `adminUsers`, `applications`, `reviewQueue` + `_nextXxxId` counters
- `TODAY = new Date('2026-05-13')` — วันที่ตรึงไว้สำหรับ demo (อย่าใช้ `new Date()`)

### Modal pattern (มี ~25 modals)
```html
<div class="modal-backdrop" id="xxxModal">
  <div class="modal">...</div>
</div>
```
เปิด/ปิดด้วยการ toggle class `.open` บน `.modal-backdrop` · ESC key handler มีอยู่แล้ว

### Schema-driven CRUD (`ENTITY_FIELDS`, ~บรรทัด 13550)
Admin form ทุกตัวสร้างจาก schema → ใช้ `openAdmEdit(entity, item)` · entities: `partner`, `program`, `specialist`, `cert`, `booking`, `gateway`, `language`, `template`, `review`

### i18n (`i18n[lang][key]`, ~บรรทัด 11465)
- 4 ภาษา: EN (100%) · TH (92%) · ZH (71%) · KO (64%) · fallback → EN
- ใช้ `data-i18n="key"` บน element เพื่อแปล `textContent`
- ใช้ `data-i18n-attr="placeholder" data-i18n-key="..."` เพื่อแปล attribute
- เพิ่มภาษา = append `LANG_REGISTRY` + เติม dict

### Currency (`FX`, ~บรรทัด 11428)
THB (base) · USD (1/36.5) · CNY (1/5.05) · ใช้ `fmt(amountThb)` format ตาม `state.currency`

### Partner Content CMS (PCMS)
Modal เดียว (`pcmsModal`, บรรทัด 9580) ที่จัดการ Video / Photos / Story / Programs / Certifications / Specialists ของ partner — ทุกการ save → `submitForReview()` → เข้า `admState.reviewQueue` รอ Admin อนุมัติ

---

## Demo Constants สำคัญ

| ค่า | ที่มา |
|---|---|
| `TODAY` = 2026-05-13 | บรรทัด ~11443 |
| Booking window | min 6 ชม. · max 60 วัน |
| Slot auto-refresh | 30 วินาที (`SLOT_REFRESH_INTERVAL_MS`) |
| Service status refresh | 60 วินาที |
| Cancellation tiers | Flex 24h · Semi 7d · Best non-refundable |
| VAT | 7% |
| Reference ID format | `WLN-CM-XXXXXX` |

---

## ข้อควรระวัง (จุดที่ prototype ต่างจาก production)

- **ไม่มี persistence** — refresh = reset state (mock data ทั้งหมด)
- **Password ไม่ตรวจ** — login form รับ input ใดก็ได้
- **Video/Map/Payment/Tax invoice** = mock (alert หรือ placeholder)
- **ไม่มี backend / API** — ทุก action ทำงานใน JS เท่านั้น

---

## เอกสารเพิ่มเติม

อ่าน `SPEC.md` เมื่อต้องการ:
- รายละเอียดเต็มของแต่ละ page (sub-sections, components)
- รายการ modal ทั้งหมดพร้อมบรรทัด
- User flows (booking happy path, partner onboarding, content publish, review flow)
- Role-based permission model (Guest / Partner / Admin / Super Admin)
- Approval workflow (3-stage partner application + content review queue)
