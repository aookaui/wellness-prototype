# 📘 Wellness Marketplace Platform · Spec Document

> เอกสารสรุปความสามารถและสถาปัตยกรรมของ `Wellness_Platform_Prototype.html`
> Single-file prototype (HTML + CSS + JS inline) · 17,943 บรรทัด · ~1 MB
> Target market: **Chiang Mai (Pilot)** ขยายไปยัง Bangkok / Phuket / Krabi

---

## 1. ภาพรวมโปรเจกต์

แพลตฟอร์ม **Marketplace ด้าน Wellness** สำหรับจองคอร์ส / สถานบริการ / ผู้เชี่ยวชาญ (โยคะ · เซาด์บาธ · สปา · ดีท็อกซ์ · อาบป่า · พิธีชงชา · สมุนไพร · รีทรีท ฯลฯ)

### กลุ่มผู้ใช้
| Role | ทำอะไรได้ | ที่เข้าถึง |
|---|---|---|
| **Guest** | ค้นหา · ดูรายละเอียด · จอง · ชำระเงิน · ทิ้งรีวิว | Home, Partner, Booking, Checkout, Confirmation |
| **Partner** | จัดการเนื้อหาเฉพาะของตัวเอง (CMS) · ดูการจอง · ดูรายได้ · ดูรีวิว · **แต่เผยแพร่เองไม่ได้** | Partner Portal |
| **Admin** | CRUD ทุก entity · อนุมัติเนื้อหา · ออก Tax Invoice · จัดการ slot · review queue | Admin Panel |
| **Super Admin** | ทุกอย่าง + จัดการผู้ใช้ Admin · ตั้งค่าระบบ | Admin Panel (สิทธิ์เต็ม) |

### แนวคิดหลัก
- **Multi-language** 4 ภาษา (EN / TH / ZH / KO) ผ่าน plug-in architecture (i18next-compatible)
- **Multi-currency** (THB / USD / CNY) คำนวณจากอัตราคงที่
- **Multi-channel booking sources** (Website · Walk-in · Phone · LINE · Email · Partner direct)
- **Approval workflow** — Partner แก้ไขเนื้อหา → ส่งคำขอ → Admin ตรวจสอบ → กดเผยแพร่
- **Real-time slot manager** — Admin เห็นทุกรอบของทุก partner · เพิ่ม override slot ได้
- **3-level review** — ลูกค้ารีวิว Partner · Program · Specialist แยกกัน (จากอีเมลฉบับเดียว)

---

## 2. โครงสร้างไฟล์

```
Wellness_Platform_Prototype.html (17,943 lines)
├─ <head>                    [1–7]      meta + Google Fonts (Inter + Sarabun)
├─ <style>                   [8–4735]   CSS ทั้งหมด (design tokens · components · responsive)
├─ <header class="topnav">   [4740–4779] Top navigation (search · province · language · auth · partner CTA)
├─ Mobile drawer             [4782–4831] Mobile menu + sticky CTA bar
├─ <main>                    [4833–9172]
│   ├─ HOME                  [4836]
│   ├─ PARTNER detail        [4939]
│   ├─ BOOKING               [5540]
│   ├─ CHECKOUT              [5925]
│   ├─ CONFIRMATION          [6150]
│   ├─ ADMIN PANEL           [7412]
│   └─ PARTNER PORTAL        [8422]
├─ Modals (≈ 25 modals)      [9174–11309]
├─ Chatbot widget            [11225–11273]
├─ Footer                    [11276–11292]
├─ Photo Lightbox            [11295–11309]
└─ <script>                  [11311–17939] JavaScript ทั้งหมด
```

---

## 3. Design System

### 3.1 Color Tokens (CSS Variables — บรรทัด 10–31)
| Token | Value | ใช้กับ |
|---|---|---|
| `--primary` | `#0e7c5e` | สี brand หลัก (เขียวเข้ม) |
| `--primary-dark` | `#0a5e47` | hover · headers |
| `--primary-light` | `#e7f4ef` | background สำหรับ pill / banner |
| `--coral` | `#ff6b4a` | CTA หลัก · badge ที่ต้องการเน้น |
| `--coral-dark` | `#e85a3a` | hover CTA |
| `--gold` | `#d4a554` | award / review reward |
| `--sky` | `#5dade2` | info accent |
| `--bg` | `#faf9f6` | พื้นหลังหน้าเว็บ |
| `--text` / `--text-soft` / `--muted` | `#1a2e2a` / `#3d4f4a` / `#6b7a76` | ลำดับชั้นตัวอักษร |

### 3.2 Radius / Shadow
- Radius: `12px` (default) · `20px` (large) · `999px` (pill)
- Shadow tiers: `--shadow-sm` · `--shadow` · `--shadow-lg`

### 3.3 Typography
- Latin: **Inter** (400, 500, 600, 700, 800)
- Thai: **Sarabun** (400, 500, 600, 700)

### 3.4 Components ที่ใช้ซ้ำ
`.btn` (primary/outline/ghost) · `.adm-pill` (status pill) · `.adm-card` · `.adm-table` · `.adm-kpi-card` · `.dropdown` · `.modal-backdrop` · `.story-tab` · `.tier-option` · `.month-cal-*` · `.adm-feed-item`

---

## 4. Pages

### 4.1 🏠 HOME (`data-page="home"`, บรรทัด 4836)
**Hero** — gradient พื้นเขียว + ภาพ background · มี search box 4 ช่อง (What / Where / When / Search)

**Category strip** — 8 หมวด: Yoga & Meditation · Sound Bath · Nutrition · Spa · Forest Bathing · Tea · Herbal · Retreat

**Browse section** — Layout 2 คอลัมน์
- Filter panel (Category · Price · Certification)
- Result grid (3 คอลัมน์) มี sort by rating / price / reviews
- Counts ที่ filter อัปเดตจาก mock data จริง
- Mobile: ปุ่มลอย `mobile-filter-fab`

### 4.2 🌿 PARTNER DETAIL (บรรทัด 4939)
- Hero gallery 5 รูป (1 main + 4 thumbs · มี video tag)
- Title + meta + verified badge + certifications
- **Multi-language story tabs** (EN / TH / ZH / KO) · KO มีสถานะ DRAFT
- Video player (mock · alert พร้อม HLS streaming claim)
- Programs · Specialists · Reviews · Map · FAQ
- Side: sticky booking card

### 4.3 📅 BOOKING (บรรทัด 5540, **Agoda-style**)
- Gallery hero + title actions (Save / Share)
- Anchor tab nav: Overview · What's included · Select option · Reviews · Location · FAQ
- About / Highlights (6 icon cards) / Included vs Not Included / Important info / Reviews / Location / FAQ
- **Booking selector**: Calendar + Time dropdown + **3 Pricing Tiers**
  - 🛡 **Flexible** — ฿1,490 — Free cancel 24h before
  - 🛡 **Semi-Flexible** ⭐ recommended — ฿1,390 — Free cancel 7 days before
  - 💰 **Best Price** — ฿1,290 — Non-refundable
- Sticky right summary card · Continue to checkout

**Constraint window**: lead 6 ชั่วโมง · max 60 วัน · sync ทุก 30 วินาที

### 4.4 💳 CHECKOUT (บรรทัด 5925)
- Step 1: Contact details (first/last name · email · phone · country)
- Step 2: Guests counter
- Step 3: Special requests
- Step 4: Tax invoice form (optional · VAT 7% · บริษัท · Tax ID · สาขา)
- Step 5: Payment method selection
  - QR / PromptPay · บัตรเครดิต · TrueMoney · Alipay · WeChat Pay · LINE Pay
- Step 6: Notification channel (email / SMS / LINE / WeChat)
- Sticky right: Order summary with currency switcher

### 4.5 ✅ CONFIRMATION (บรรทัด 6150)
- Big checkmark + reference ID `WLN-CM-XXXXXX`
- Booking details · directions · map · travel mode selector (Grab / drive / songthaew)
- Email preview (multi-language tabs)
- **Cancellation deadline countdown**
- ลิงก์ดู tax invoice / cancel booking / add to calendar

### 4.6 ⚙️ ADMIN PANEL (บรรทัด 7412)
**Sidebar sections** (3 หมวดหลัก + ระบบ):

#### ภาพรวม
- 📊 Dashboard (KPI · chart 7 วัน · top partners · activity feed)

#### จัดการเนื้อหา
- 🏢 พาร์ตเนอร์ (6) — รายการ partners + ปุ่มเปิด PCMS
- 📋 ใบสมัครพาร์ตเนอร์ (4) — 3-stage pipeline (new → docs → onboard) + 4-eyes principle
- 🌿 โปรแกรม (124) — มี language switcher
- 👥 ผู้เชี่ยวชาญ
- 🏆 การรับรอง (2 expiring)

#### การดำเนินงาน
- 🔔 ขออนุมัติเผยแพร่ (5) — review queue สำหรับเนื้อหาจาก Partner
- 📅 การจอง (24) — filter ด้วย status/source/tier/date
- 🪑 จัดการรอบเวลา — Real-time, KPI cards (total/full/hot/open), grouped by date, override slot
- 📄 ใบกำกับภาษี (2) — VAT 7%
- 💬 รีวิว (3) — 3-level moderation

#### ตั้งค่าระบบ
- 🌐 ภาษา — coverage management
- 💳 ช่องทางชำระเงิน — provider + fees
- 📬 การแจ้งเตือน — email/SMS templates × 4 languages

#### ระบบ
- 🔐 ผู้ใช้งาน Admin (Super Admin only)
- 👤 ข้อมูลลูกค้า
- ⚙️ ตั้งค่าระบบ

### 4.7 🏢 PARTNER PORTAL (บรรทัด 8422)
- Top bar: partner brand + user avatar + logout
- Stats banner: bookings 30d · revenue 30d · rating
- **Scope notice** — เน้นย้ำว่าเห็นเฉพาะข้อมูลของตัวเอง
- Pending review banner (เมื่อมีคำขออยู่ในคิว Admin)
- **Quick actions** 7 cards:
  - 🎬 จัดการวิดีโอ · 📸 Photo Gallery · ✍️ Storytelling · 🌿 Programs · 🏆 Certifications · 👥 Specialists · 👁 ดู Profile
- **Collapsible "ขอบเขตสิทธิ์"** — ✓ ทำได้ vs ✗ ทำไม่ได้
- Recent bookings · Review email preview (3-level · 4 languages)

---

## 5. Modals (≈ 25 ตัว)

| Modal ID | บรรทัด | วัตถุประสงค์ |
|---|---|---|
| `confirmModal` | 9177 | Confirmation dialog (พร้อม note field option) |
| `admAdminUserModal` | 9199 | เพิ่ม/แก้ admin user (Super Admin only) |
| `admEditModal` | 9264 | Generic CRUD editor (driven by `ENTITY_FIELDS`) |
| `admViewModal` | 9281 | Generic detail viewer |
| `certDocModal` | 9295 | ดูเอกสาร certification |
| `partnerBookingModal` | 9337 | รายละเอียดการจอง (มุมมอง Partner) |
| `admBookingDetailModal` | 9391 | รายละเอียดการจอง (มุมมอง Admin) |
| `templateEditModal` | 9449 | แก้ไข email/SMS template |
| `templatePreviewModal` | 9492 | Preview template |
| `cancelBookingModal` | 9509 | Cancel flow + refund preview |
| **`pcmsModal`** | **9580** | **Partner Content CMS** — 5 panes (Video · Photos · Story · Programs · Certifications · Specialists) |
| `slotAddModal` | 10238 | เพิ่ม Override slot |
| `slotDetailModal` | 10296 | ดูรายชื่อ booking ในรอบ |
| `programFormModal` | 10320 | เพิ่ม/แก้โปรแกรม |
| `reviewDetailModal` | 10402 | Admin ตรวจคำขอเผยแพร่ |
| `pappModal` | 10442 | Partner Application review (Multi-tab · 4-eyes approval) |
| `adminLoginModal` | 10672 | Admin sign-in |
| `authModal` | 10708 | Partner sign-in |
| `partnerModal` | 10746 | Become a Partner — sign-up form + document upload |
| `omnichannelModal` | 11107 | Admin preview รวมทุก channel |

---

## 6. JavaScript Architecture

### 6.1 Global State (บรรทัด 11415)
```js
const state = {
  lang: 'en',
  province: 'Chiang Mai',
  page: 'home',
  selectedTier: { id, price, label },
  selectedPayment: { id, fee, label },
  guests: 2,
  selectedDate, cancellationDeadline,
  currency: 'THB',
  loggedInPartner: null  // {partnerId, name, email, avatar}
};
```

ค่าตรึงสำหรับ demo: `TODAY = new Date('2026-05-13')`

### 6.2 Mock Data Layer

#### `programs[]` (home cards, บรรทัด 11447) — 8 entries
ฟิลด์: `id · title · partner · cat · img · price · rating · reviews · badges[] · indicators[]`

#### `partnersData[]` (featured cards, บรรทัด 11458) — 3 entries
ฟิลด์: `id · name · loc · img · rating · reviews · programs · badges[]`

#### `admState` (state store ของ Admin, บรรทัด 13343)
```
{
  partners:     [6 entries · id 1–6]
  programs:     [5 entries · id 101–105 · มี multi-lang names + schedule]
  bookings:     [8 entries · WLN-CM-058354 → 058391]
  specialists:  [6 entries · id 301–306]
  adminUsers:   [5 entries · roles: super_admin / admin / cs_agent]
  applications: [6 entries · 3-stage pipeline]
  reviewQueue:  [คำขออนุมัติเนื้อหา]
  _nextXxxId:   counters สำหรับ auto-increment
}
```

#### `PARTNER_CREDENTIALS` (บรรทัด 13167)
6 บัญชี partner demo (email → `{partnerId, name, avatar}`) · password ไม่ตรวจสอบ (input ไหนก็ login)

### 6.3 i18n System (บรรทัด 11465–11947)
**Translation dictionary**: `i18n[lang][key]` (EN ครบ · TH/ZH/KO บางส่วน · fallback → EN)

**`LANG_REGISTRY`** (บรรทัด 11897) — plug-in pattern:
```js
[
  { code: 'en', native: 'English',  coverage: 100, badge: 'default' },
  { code: 'th', native: 'ไทย',      coverage: 92,  badge: 'pilot' },
  { code: 'zh', native: '中文 (简体)', coverage: 71 },
  { code: 'ko', native: '한국어',    coverage: 64 },
]
```

**กลไก**:
- `data-i18n="key"` → replace `textContent`
- `data-i18n-attr="placeholder" data-i18n-key="..."` → replace attribute
- รองรับ RTL (`rtl: false/true` ใน registry) แต่ยังไม่มีภาษา RTL
- `showCoverageBanner()` แสดง banner เมื่อ coverage < 100%
- `formatLocalDate()` รองรับ พ.ศ. (Buddhist Era) · 周/요일 · ฯลฯ

### 6.4 Currency System (บรรทัด 11428)
```js
const FX = {
  THB: { rate: 1,        symbol: '฿', decimals: 0 },
  USD: { rate: 1/36.5,   symbol: '$', decimals: 2 },
  CNY: { rate: 1/5.05,   symbol: '¥', decimals: 2 },
};
```
`fmt(amountThb)` คำนวณและ format ตาม `state.currency`

### 6.5 Calendar / Slot System
- **Customer booking calendar** (`bookingCalendar`) — รวม schedule จาก program + override slots
- **Admin booking calendar** (ใน `admEditModal`)
- **Slot Manager** — auto-refresh ทุก 30 วินาที (`SLOT_REFRESH_INTERVAL_MS`)
- รอบของ program อยู่ใน `admState.programs[].schedule = { days[], slots[{start, end, capacity}] }`
- `seedDemoSlotBookings()` สุ่มผู้จองเพื่อ demo เต็ม / ใกล้เต็ม / ว่าง

### 6.6 ENTITY_FIELDS (CRUD framework, บรรทัด 13550)
Schema-driven form builder · `openAdmEdit(entity, item)` อ่าน schema แล้ว render เป็น form อัตโนมัติ
- Entities: `partner · program · specialist · cert · booking · gateway · language · template · review`
- รองรับ field type: text, select, date, time, number, multi-lang text, partner-dependent select

### 6.7 Notification Templates (บรรทัด 15134, `TEMPLATE_LIBRARY`)
Email/SMS template ที่ละภาษา (en/th/zh/ko) ต่อประเภทเหตุการณ์ — มี preview · มี placeholder substitution

### 6.8 Partner Content CMS (PCMS, บรรทัด 9580 + 17064–17775)
Modal เดียวที่จัดการทุกอย่างของ partner เนื้อหา:
- **Video** — upload progress simulation · 3-min cap
- **Photo Gallery** — drag & reorder · set cover · remove
- **Storytelling** — 4 languages · Rich text mock · auto-translate button
- **Programs** — เพิ่ม/แก้/ลบ + multi-lang names + tier + schedule
- **Certifications** (§3.3) — upload doc + expiry tracking
- **Specialists** (§3.4) — bio + langs + expertise

ทุกการเปลี่ยนแปลง → `submitForReview(payload)` → เข้า `admState.reviewQueue` รอ Admin

### 6.9 Service Hour Computation (บรรทัด 13076)
`computeServiceStatus()` — รัน setInterval ทุก 60 วินาทีเพื่ออัปเดต status (เปิด/ปิด/เร็วๆ นี้)

### 6.10 INIT (บรรทัด 17901)
ลำดับ bootstrap เมื่อ DOMContentLoaded:
1. `renderGrids()` (home cards)
2. `renderLangDropdown()` + `renderMobileLangs()`
3. `applyI18n()` + `updateLocalizedDates()`
4. `updateCheckoutTotal()` + `computeServiceStatus()` + interval
5. `renderAdmPartners()` + `renderAdmPrograms()` + `renderAdmBookings()`
6. `renderPapp()` + `renderReviewQueue()` + badge
7. `populateCheckoutCountry()` + `renderAdminUsers()`
8. Escape key handlers + responsive admin toggle

---

## 7. Role-Based Permission Model

### Partner Portal Scope
- ✅ จัดการ Video / Photos / Story / Programs / Certs / Specialists ของตัวเอง
- ✅ ดู booking · revenue · reviews ของตัวเอง
- ✅ ตอบรีวิว
- ❌ เห็น/แก้ partner อื่น
- ❌ ออก Verified Badge (admin เท่านั้น)
- ❌ ตั้งค่า system (payment, language)
- ❌ **เผยแพร่เนื้อหาโดยตรง** — ต้องส่ง review queue
- เน้นข้อความ: scoped permission บังคับใช้ที่ระดับ API + UI

### Admin Roles
| Role | สิทธิ์ |
|---|---|
| `super_admin` | ทุกอย่าง + Admin users management |
| `admin` | CRUD content + ops + system settings |
| `cs_agent` | จำกัด — รับเรื่องลูกค้า · ดูข้อมูล · ไม่แก้ไขโครงสร้าง |

### Approval Workflows
**A. Partner Application (3 stages)**
1. **ส่งใบสมัคร** (~5 นาที, auto-checks: Tax ID dup · blacklist · image © · external reviews)
2. **ตรวจสอบเอกสาร** (~2 วัน, 8-item checklist, **4-eyes principle**)
3. **เริ่มเปิดรับลูกค้า** (สูงสุด 7 วัน, training + welcome promo 10%)

ปฏิเสธได้พร้อมเหตุผล · ยื่นใหม่ได้หลัง 90 วัน

**B. Content Review Queue**
Partner save → submit → queue → admin approve → publish → email notify partner

---

## 8. Key User Flows

### Booking flow (Happy path)
```
Home → Browse/Filter → Program card click → Partner detail
  → "Book now" → Booking page
    → Pick date (calendar) → Pick time (dropdown)
    → Pick tier (Flex / Semi / Best)
  → Continue → Checkout
    → Fill contact · Choose guests · Optional tax invoice
    → Choose payment method · Choose notification channel
  → Confirm → Confirmation page (WLN-CM-XXXXXX)
    → Email sent · Calendar add · Directions
```

### Partner Onboarding flow
```
Home → "Become a Partner" → Application form (5 docs)
  → submit → admState.applications[stage='new']
  → Admin review (modal · approve/reject/request docs)
  → 4-eyes principle (Reviewer + Approver)
  → approved → onboarding (CMS training + media + pricing)
  → Partner account created → Welcome email + 10% promo
```

### Content Publish flow
```
Partner Portal → PCMS modal → edit Video/Photos/Story/etc.
  → Save → submitForReview() → reviewQueue (status: pending)
  → Admin Panel → reviewQueue → reviewApprove(id)
  → status: published → Partner gets email notification
  → Content live on Partner Detail page
```

### Review flow (3-level)
```
Booking marked "completed" (by Partner)
  → Auto-email after 1 hour (in customer's language)
  → 3-level rating in one email:
     🏢 Partner (atmosphere/hygiene)
     🌿 Program (content/duration)
     👤 Specialist (skill/care)
  → Submit → 5% off next booking
  → Admin moderation (approve all or per-level if spam)
  → Published on site
```

---

## 9. Demo Constants & References

| ค่า | ใช้ที่ไหน |
|---|---|
| **Today** = 2026-05-13 | `TODAY` (บรรทัด 11443) |
| **FX rates** | THB=1, USD=1/36.5, CNY=1/5.05 |
| **Booking window** | min 6 ชม. · max 60 วัน |
| **Slot auto-refresh** | 30 วินาที |
| **Service status refresh** | 60 วินาที |
| **Coverage banner timeout** | 6 วินาที |
| **Review email delay** | 1 ชั่วโมงหลัง service done |
| **Cancellation tiers** | Flex 24h · Semi 7d · Best non-refundable |
| **VAT** | 7% |
| **Welcome promo** | 10% (30 วันแรกของ partner ใหม่) |
| **Review reward** | 5% off next booking |
| **Reject reapply cooldown** | 90 วัน |
| **Partner SLA** | Admin reply 4–24 ชม. |

---

## 10. ข้อสังเกตทางเทคนิค

### จุดแข็ง
- **Schema-driven CRUD** — เพิ่ม entity ใหม่ทำได้โดยเติม `ENTITY_FIELDS` แทบไม่ต้องเขียน UI
- **Plug-in i18n** — เพิ่มภาษาใหม่ = แค่ append `LANG_REGISTRY` + เติม dict
- **Multi-lang ระดับ field** — เช่น `programs[].names = { en, th, zh, ko }`
- **Approval workflow** ครบทั้ง Partner application + Content publishing
- **3-level review** + **multi-channel booking source** เป็น domain insight ที่ละเอียด

### ข้อจำกัด (เพราะเป็น prototype)
- ทุกอย่างอยู่ในไฟล์เดียว (ไม่มี build step, ไม่มี backend)
- Mock data hardcoded · ไม่มี persistence (refresh = reset)
- Password ไม่ตรวจสอบจริง (input อะไรก็ login ได้)
- Video player, Map, Payment gateway, Tax invoice export เป็น mock (alert / placeholder)
- ไม่มี route จริง — ใช้ `.page.active` toggle ใน DOM
- ไฟล์ขนาด 1 MB · load ครั้งเดียวทุกหน้า (ไม่มี code-split)

### ตำแหน่งสำคัญสำหรับการ extend
- เพิ่ม **page** ใหม่: เพิ่ม `<section class="page" data-page="xxx">` + เรียก `showPage('xxx')`
- เพิ่ม **entity**: เติม `admState.<entity>[]` + `ENTITY_FIELDS.<entity>` + `renderAdm<Entity>()` + sidebar item
- เพิ่ม **ภาษา**: เติม `LANG_REGISTRY[]` + dict ใน `i18n` + (ถ้ามี) field `<entity>.names.<lang>`
- เพิ่ม **modal**: ทำตาม pattern `<div class="modal-backdrop" id="xxx">...</div>` + `open/close` functions + ใช้ class `.open`
- เพิ่ม **payment method**: เติมใน `PAYMENT_LABELS` + `renderPaymentDetail()` + checkout selector

---

_เอกสารนี้สร้างจากการอ่านโค้ดทั้งไฟล์ · อาจมีรายละเอียดเล็กน้อยที่ค้นพบเพิ่มเติมเมื่อทำงานจริง — แจ้งได้ทุกเมื่อให้อัปเดต_
