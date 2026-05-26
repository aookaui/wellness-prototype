# 📘 Wellness Marketplace Platform · Spec Document

> เอกสารสรุปความสามารถและสถาปัตยกรรมของ `Wellness_Platform_Prototype.html`
> Single-file prototype (HTML + CSS + JS inline) · ~18,278 บรรทัด · ~1 MB
> Target market: **Chiang Mai (Pilot)** ขยายไปยัง Bangkok / Phuket / Krabi

> 📝 **Last updated**: 2026-05-26 — สะท้อนการเปลี่ยนแปลงตั้งแต่ initial commit (รายละเอียดท้ายเอกสาร §11 Changelog)

---

## 🌟 สรุปเข้าใจง่าย (TL;DR)

### มันคืออะไร
แพลตฟอร์มจอง **คอร์ส wellness** (โยคะ · สปา · นั่งสมาธิ · อาบป่า · ชงชา ฯลฯ) — คล้าย **Agoda แต่สำหรับสุขภาพและการพักผ่อน** เริ่มที่เชียงใหม่ก่อน แล้วค่อยขยายไป กรุงเทพ ภูเก็ต กระบี่

### ใครใช้ทำอะไรบ้าง
| คน | ทำอะไรได้ |
|---|---|
| **ลูกค้า** | ค้นหา → ดูรายละเอียด → จอง → จ่ายเงิน → รีวิว |
| **พาร์ตเนอร์** (ร้าน/ครู) | แก้เนื้อหาของตัวเอง (รูป วิดีโอ โปรแกรม) · ดูยอดจอง · ตอบรีวิว |
| **Admin** | ดูแลทุกอย่าง · ออกใบกำกับภาษี · จัดการรอบเวลา · moderate รีวิว |
| **Super Admin** | เหมือน Admin + ตั้งค่าระบบ + สร้าง Admin คนอื่น |

> 💡 พาร์ตเนอร์ไม่มี **login แยก** แล้ว — Admin เป็นคนเปิด CMS ให้แก้ (ผ่านปุ่ม "📝 เนื้อหา" ในหน้า Programs)

### มีกี่หน้า (6 หน้า)
1. **Home** — หน้าแรก ค้นหา/กรองคอร์ส
2. **Partner Detail** — รายละเอียดร้าน + **จองในนี้เลย** (เลือกวัน เวลา ราคา จำนวนคน)
3. **Checkout** — กรอกข้อมูล + จ่ายเงิน
4. **Confirmation** — สรุปการจอง + เลขอ้างอิง + แผนที่
5. **Admin Panel** — หลังบ้าน
6. **Partner Portal** — หลังบ้านพาร์ตเนอร์

> ⚠️ เดิมมี "หน้า Booking แยก" — **ตัดออกแล้ว** เอาไปฝังในหน้า Partner เลย (เร็วและง่ายกว่า)

### รองรับ 4 ภาษา · 4 สกุลเงิน
- ภาษา: **EN · ไทย · 中文 · 한국어**
- เงิน: **THB · USD · CNY · KRW** — สลับอัตโนมัติตามภาษา (เช่นเลือกเกาหลี → แสดง ₩)
- ครอบคลุมตั้งแต่หน้าแรก ยัน หลังบ้าน Admin · ยัน Calendar (เปลี่ยนปีพ.ศ. ↔ ค.ศ. อัตโนมัติ)

### ราคา 3 แบบต่อโปรแกรม (Agoda-style)
| แบบ | ราคา | ยกเลิกได้ |
|---|---|---|
| 🛡 **Flexible** | สูงสุด | ยกเลิกฟรี 24 ชม.ก่อน |
| 🛡 **Semi-Flexible** ⭐ แนะนำ | กลาง | ยกเลิกฟรี 7 วันก่อน |
| 💰 **Best Price** | ถูกสุด | คืนเงินไม่ได้ |

### ช่องทางจ่ายเงิน
QR/PromptPay · บัตรเครดิต · TrueMoney · Alipay · WeChat Pay · LINE Pay

### หลังบ้าน Admin (4 หมวด)
- **Overview** → Dashboard (สถิติ กราฟ ยอดจอง)
- **Content** → จัดการร้าน / โปรแกรม / ผู้เชี่ยวชาญ / ใบรับรอง
- **Operations** → การจอง / รอบเวลา / ใบกำกับภาษี / รีวิว
- **Settings** → ภาษา / Payment / Notification template

### ของเด็ดทางเทคนิค (อธิบายง่ายๆ)
- **ไฟล์เดียว ~18,000 บรรทัด** — เปิดใน browser ได้เลย ไม่ต้อง install อะไร
- **Mock data ทั้งหมด** — refresh = รีเซ็ตหมด (เพราะเป็น prototype)
- **เพิ่มภาษาใหม่ง่ายมาก** — แค่เติม dictionary + lang registry ไม่ต้องแก้ UI
- **เพิ่มฟอร์มใหม่ง่ายเหมือนกัน** — มี Schema-driven CRUD (`ENTITY_FIELDS`) แค่เพิ่ม schema ก็ได้ฟอร์มเลย

### สิ่งที่ตัดออก (เทียบเวอร์ชันแรก)
- ❌ Partner Sign in / Become a Partner
- ❌ ขั้นตอนสมัครพาร์ตเนอร์ 3 ระดับ (4-eyes approval)
- ❌ Queue ขออนุมัติเผยแพร่เนื้อหา (พาร์ตเนอร์ save แล้ว live เลย)
- ❌ รีวิว 3-level (พาร์ตเนอร์/โปรแกรม/ผู้เชี่ยวชาญ) → รวมเป็นบล็อกเดียว
- ❌ หน้า Booking แยก → ฝังใน Partner Detail
- ❌ PCI DSS references (เพราะเป็น mock ไม่ได้ certify จริง)

### จำง่ายๆ
> **Prototype นี้คือเครื่องมือสาธิต** ที่กดได้ทุกปุ่ม · เห็นภาพ flow จริงทั้งฝั่งลูกค้า/พาร์ตเนอร์/แอดมิน · รองรับหลายภาษาและหลายเงิน · แต่ยังไม่เชื่อม backend / payment จริง

---

> 📚 **หากต้องการรายละเอียดเชิงเทคนิค** (line numbers, function names, data structures, modal IDs) ดูในเนื้อหาด้านล่าง §1–§11

---

## 1. ภาพรวมโปรเจกต์

แพลตฟอร์ม **Marketplace ด้าน Wellness** สำหรับจองคอร์ส / สถานบริการ / ผู้เชี่ยวชาญ (โยคะ · เซาด์บาธ · สปา · ดีท็อกซ์ · อาบป่า · พิธีชงชา · สมุนไพร · รีทรีท ฯลฯ)

### กลุ่มผู้ใช้
| Role | ทำอะไรได้ | ที่เข้าถึง |
|---|---|---|
| **Guest** | ค้นหา · ดูรายละเอียด · จอง · ชำระเงิน · ทิ้งรีวิว | Home, Partner, Checkout, Confirmation |
| **Partner** | จัดการเนื้อหาเฉพาะของตัวเอง (CMS) · ดูการจอง · ดูรายได้ · ดูรีวิว | Partner Portal (เข้าผ่าน CMS button ใน Admin Programs page) |
| **Admin** | CRUD ทุก entity · ออก Tax Invoice · จัดการ slot · review moderation | Admin Panel |
| **Super Admin** | ทุกอย่าง + จัดการผู้ใช้ Admin · ตั้งค่าระบบ | Admin Panel (สิทธิ์เต็ม) |

> ℹ️ **Partner Sign-in / Become a Partner ถูกถอดออกจาก Prototype** — Partner Portal เข้าถึงผ่าน CMS button ในหน้า Admin Programs (จะ scope ให้ partner ของ program นั้นๆ เท่านั้น)

### แนวคิดหลัก
- **Multi-language** 4 ภาษา (EN / TH / ZH / KO) ผ่าน plug-in architecture (i18next-compatible)
- **Multi-currency** (THB / USD / CNY / KRW) — auto-switch ตามภาษา และมี currency switcher
- **Multi-channel booking sources** (Website · Walk-in · Phone · LINE · Email · Partner direct)
- **Real-time slot manager** — Admin เห็นทุกรอบของทุก partner · เพิ่ม override slot ได้
- **Review moderation** — รีวิวจากลูกค้าผ่าน Admin moderation ก่อนเผยแพร่

---

## 2. โครงสร้างไฟล์

```
Wellness_Platform_Prototype.html (~18,278 lines)
├─ <head>                    [1–7]      meta + Google Fonts (Inter + Sarabun)
├─ <style>                   [8–4189]   CSS ทั้งหมด (design tokens · components · responsive)
├─ <header class="topnav">   [4191–4231] Top navigation (search · province · language · Admin button)
├─ Mobile drawer             [4234–4280] Mobile menu + sticky CTA bar
├─ <main>                    [4282–7574]
│   ├─ HOME                  [4283]
│   ├─ PARTNER detail        [4391]
│   ├─ CHECKOUT              [4683]
│   ├─ CONFIRMATION          [4922]
│   ├─ ADMIN PANEL           [6037]
│   └─ PARTNER PORTAL        [6820]
├─ Modals (17 ตัว)            [7579–8923]
├─ Chatbot widget            [~9020]
├─ Footer                    [~8975]
├─ Photo Lightbox            [~9100]
└─ <script>                  [~9110–18275] JavaScript ทั้งหมด
```

> ⚠️ **หน้า BOOKING แยก ถูกยกเลิก** — booking flow ฝัง inline ในหน้า Partner Detail แล้ว (Agoda-style program cards / AGDP)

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
`.btn` (primary/outline/ghost) · `.adm-pill` (status pill) · `.adm-card` · `.adm-table` · `.adm-kpi-card` · `.dropdown` · `.modal-backdrop` · `.story-tab` · `.tier-option` · `.month-cal-*` · `.adm-feed-item` · `.agdp-*` (program card collapsed/expanded)

---

## 4. Pages (6 หน้า)

### 4.1 🏠 HOME (`data-page="home"`, บรรทัด 4283)
**Hero** — gradient พื้นเขียว + ภาพ background · มี search box 4 ช่อง (What / Where / When / Search)

**Category strip** — 8 หมวด: Yoga & Meditation · Sound Bath · Nutrition · Spa · Forest Bathing · Tea · Herbal · Retreat

**Browse section** — Layout 2 คอลัมน์
- Filter panel (Category · Price · Certification) — i18n-ready, ปุ่ม "Clear filters"
- Result grid (3 คอลัมน์) มี sort by rating / price / reviews
- Counts ที่ filter อัปเดตจาก mock data จริง · cards ผ่าน re-render hook (รี-render เมื่อสลับภาษา)
- Mobile: ปุ่มลอย `mobile-filter-fab`

### 4.2 🌿 PARTNER DETAIL (บรรทัด 4391)
- Hero gallery 5 รูป (1 main + 4 thumbs · มี video tag)
- Title + meta + verified badge + certifications (Verified Partner / Public Health Standard)
- **Multi-language story tabs** (EN / TH / ZH / KO) · KO มีสถานะ DRAFT · auto-sync กับ `state.lang`
- Video player (mock · alert พร้อม HLS streaming claim)
- Programs (AGDP cards) · Specialists · Reviews · Map · FAQ
- **Available Programs** section
  - 7-day date strip (localized labels: EN/TH/ZH/KO ผ่าน `LOCALE_DATE`)
  - Program cards (collapsed/expanded) → mini calendar (year/month label ตามภาษา) + time dropdown + 3 pricing tiers + guests
  - **Booking selector ฝังในนี้** (Agoda-style) — ไม่มีหน้า Booking แยกอีกต่อไป
- Side: sticky booking summary card (psb-*) — Date / Time / Guests / SAVE badge / Total / Continue button → ไปที่ Checkout

**Pricing Tiers (per program)**:
- 🛡 **Flexible** — ฿1,490 — Free cancel 24h before
- 🛡 **Semi-Flexible** ⭐ recommended — ฿1,390 — Free cancel 7 days before
- 💰 **Best Price** — ฿1,290 — Non-refundable

**Constraint window**: lead 6 ชั่วโมง · max 60 วัน · sync ทุก 30 วินาที

### 4.3 💳 CHECKOUT (บรรทัด 4683)
- Step 1: Contact details (first/last name · email · phone · country)
- Step 2: Guests counter
- Step 3: Special requests
- Step 4: Tax invoice form (optional · VAT 7% · บริษัท · Tax ID · สาขา)
- Step 5: Payment method selection
  - QR / PromptPay · บัตรเครดิต · TrueMoney · Alipay · WeChat Pay · LINE Pay
- Step 6: Notification channel (email / SMS / LINE / WeChat)
- Sticky right: Order summary (bsc-*) with currency switcher + price details card
- "Read more" link → เปิด `offerDetailsModal` (รายการรวม 10 ข้อ + travelers + program name)

### 4.4 ✅ CONFIRMATION (บรรทัด 4922)
- Big checkmark + reference ID `WLN-CM-XXXXXX`
- Hero copy: "A confirmation email has been sent to ..." + Ref
- Booking details · directions · map · travel mode selector (Grab / drive / songthaew)
- Driver tracking card (i18n-ready: trips/speaks/pickup/arrives/fare/in N min)
- Notification preview: 4-language email templates (received/confirm/reminder/cancel) — แต่ละภาษามี HTML แยก
- **Show/Hide toggle** สำหรับ notification section · driven by `t()`
- **2-stage Booking Flow banner** (3 step chips + คำอธิบาย)
- **Cancellation deadline countdown**
- ลิงก์ดู tax invoice / cancel booking / add to calendar

### 4.5 ⚙️ ADMIN PANEL (บรรทัด 6037)
**Sidebar sections** (4 หมวด — sidebar i18n ครบ):

#### Overview (`adm.sec.overview`)
- 📊 **Dashboard** — KPI 4 cards (Bookings/Revenue/Active Partners/Avg Rating) · chart 7 วัน · Top Partners · Activity Feed

#### Content (`adm.sec.content`)
- 🏢 **Partners** (6) — รายการ partners + filter (province/status/category) + 8-col table
- 🌿 **Programs** (124) — multi-lang language switcher + partner filter + 8-col table + **"📝 เนื้อหา" action ปุ่มเปิด PCMS**
- 👥 **Specialists** — partner filter
- 🏆 **Certifications** (2 expiring)

#### Operations (`adm.sec.ops`)
- 📅 **Bookings** (24) — filter status (Proxy-based pill labels) / source / tier / date · 9-col table
- 🪑 **Slot Manager** — Real-time, KPI cards (total/full/hot/open), grouped by date, override slot
- 📄 **Tax Invoices** (2) — VAT 7%
- 💬 **Reviews** (3) — **single-block review per card** (รวมจาก 3-level เป็น block เดียว)

#### Settings (`adm.sec.settings`)
- 🌐 **Languages** — coverage management
- 💳 **Payment Gateways** — provider + fees
- 📬 **Notifications** — email/SMS templates × 4 languages

#### System (`adm.sec.system`)
- 🔐 **Admin Users** (Super Admin only)
- 👤 **Customers**
- ⚙️ **System Settings**

> 🗑 **ส่วนที่ถูกตัดออก**: `applications` (Partner Application 3-stage pipeline) และ `reviewQueue` (Content Review Queue) — ทั้ง nav, page, modal, JS, CSS ถูกลบทิ้ง

### 4.6 🏢 PARTNER PORTAL (บรรทัด 6820)
> 📌 **Access mode**: ไม่มี Partner Sign in แล้ว — เข้าถึงผ่านปุ่ม CMS ในหน้า Admin → Programs (กดที่ row action)

- Top bar: partner brand + user avatar + logout
- Stats banner: bookings 30d · revenue 30d · rating
- **Scope notice** — เน้นย้ำว่าเห็นเฉพาะข้อมูลของตัวเอง
- **Quick actions** 7 cards:
  - 🎬 จัดการวิดีโอ · 📸 Photo Gallery · ✍️ Storytelling · 🌿 Programs · 🏆 Certifications · 👥 Specialists · 👁 ดู Profile
- **Collapsible "ขอบเขตสิทธิ์"** — ✓ ทำได้ vs ✗ ทำไม่ได้
- Recent bookings · Review email preview (single-block · 4 languages)

> 🗑 **เอาออกจาก Portal**: "Pending review banner" — เนื่องจาก review queue ถูกถอด

---

## 5. Modals (17 ตัว)

| Modal ID | บรรทัด | วัตถุประสงค์ |
|---|---|---|
| `offerDetailsModal` | 7579 | 🆕 Offer Details popup (จาก Checkout "Read more") — รวม 10 included items + travelers + exclusion note |
| `confirmModal` | 7610 | Confirmation dialog (พร้อม note field option) |
| `admAdminUserModal` | 7632 | เพิ่ม/แก้ admin user (Super Admin only) |
| `admEditModal` | 7697 | Generic CRUD editor (driven by `ENTITY_FIELDS`) |
| `admViewModal` | 7714 | Generic detail viewer |
| `certDocModal` | 7728 | ดูเอกสาร certification |
| `partnerBookingModal` | 7770 | รายละเอียดการจอง (มุมมอง Partner) |
| `admBookingDetailModal` | 7824 | รายละเอียดการจอง (มุมมอง Admin) |
| `templateEditModal` | 7882 | แก้ไข email/SMS template |
| `templatePreviewModal` | 7925 | Preview template |
| `cancelBookingModal` | 7942 | Cancel flow + refund preview (i18n ครบ: 7 reason options + accept checkbox + refund breakdown) |
| **`pcmsModal`** | **8013** | **Partner Content CMS** — 6 panes (Video · Photos · Story · Programs · Certifications · Specialists) — shell + inner panes i18n ครบ 4 ภาษา |
| `slotAddModal` | 8618 | เพิ่ม Override slot |
| `slotDetailModal` | 8676 | ดูรายชื่อ booking ในรอบ |
| `programFormModal` | 8700 | เพิ่ม/แก้โปรแกรม |
| `adminLoginModal` | 8840 | Admin sign-in (i18n ครบ) |
| `omnichannelModal` | 8876 | Admin preview รวมทุก channel |

> 🗑 **Modals ที่ถูกถอด**: `authModal` (Partner Sign in), `partnerModal` (Become a Partner), `pappModal` (Partner Application 4-eyes), `reviewDetailModal` (Content Review Queue)

---

## 6. JavaScript Architecture

### 6.1 Global State (บรรทัด 9117)
```js
const state = {
  lang: 'en',
  province: 'Chiang Mai',
  page: 'home',
  selectedTier: { id: 'semi', price: 1390, label: 'Semi-Flexible' },
  selectedPayment: { id: 'qr', fee: 0, label: 'QR / PromptPay' },
  guests: 2,
  selectedDate: 'May 20, 2026 (Wed)',
  cancellationDeadline: 'May 13, 2026 · 14:00',
  currency: 'THB',
  loggedInPartner: null  // เก็บไว้เพื่อ compatibility · เป็น null เสมอ (Partner Sign-in ถูกถอด)
};
```

ค่าตรึงสำหรับ demo: `TODAY = new Date('2026-05-13')` (บรรทัด 9154)
`calState = { viewYear: 2026, viewMonth: 4 }` — สำหรับ Admin booking calendar

### 6.2 Mock Data Layer

#### `programs[]` (home cards, บรรทัด 9158) — 8 entries
ฟิลด์: `id · title · partner · cat · img · price · rating · reviews · badges[] · indicators[]`

#### `partnersData[]` (featured cards) — 3 entries
ฟิลด์: `id · name · loc · img · rating · reviews · programs · badges[]`

#### `admState` (state store ของ Admin, บรรทัด 13088)
```
{
  partners:     [6 entries · id 1–6]
  programs:     [5 entries · id 101–105 · multi-lang names + ISO-date schedule + drawer data]
  bookings:     [8 entries · WLN-CM-058354 → 058391]
  specialists:  [6 entries · id 301–306]
  adminUsers:   [5 entries · roles: super_admin / admin / cs_agent]
  _nextXxxId:   counters สำหรับ auto-increment
}
```
> 🗑 **เอาออกจาก admState**: `applications[]`, `reviewQueue[]` — feature ถูกถอดทั้งหมด

#### `PARTNER_CREDENTIALS`
6 บัญชี partner demo (email → `{partnerId, name, avatar}`) · เก็บไว้สำหรับ scoped CMS access จาก Admin Programs button

### 6.3 i18n System
**Translation dictionary**: `i18n[lang][key]` — รองรับ 4 ภาษา · fallback → EN

**`LANG_REGISTRY`** (บรรทัด 11942) — plug-in pattern:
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
- `t(key, fallback)` helper สำหรับ JS-rendered templates
- 🆕 **Re-render hook**: `registerI18nRerender(fn)` + `runI18nRerender()` — รี-render dynamic content (home grid, partner sidebar, AGDP cards, date strip, admin tables, status pills) เมื่อสลับภาษา
- 🆕 **Auto-sync hooks**: partner story tab + confirmation email-lang chip auto-click ตาม `state.lang`
- 🆕 **Proxy-based pill labels**: `STATUS_PILLS` / `BOOKING_STATUS_PILLS` เป็น Proxy ที่ resolve text ผ่าน `t()` ทุกครั้งที่ access
- รองรับ RTL (`rtl: false/true` ใน registry) แต่ยังไม่มีภาษา RTL
- `showCoverageBanner()` แสดง banner เมื่อ coverage < 100%
- `formatLocalDate()` รองรับ พ.ศ. (Buddhist Era) · 周/요일 · ฯลฯ

#### 🆕 `LOCALE_DATE` (บรรทัด 17661)
ตารางสำหรับ localize calendar / date strip ในหน้า Partner Detail (เดิม hardcode ภาษาไทย)
```js
{
  en|th|zh|ko: { monthsFull[], monthsShort[], dowNarrow[], dowShort[], yearOffset }
}
```
- TH ใช้ `yearOffset = 543` (Buddhist Era) · อื่นๆ = 0
- ใช้ใน: `buildAgdpMiniCalendar()` (month/dow header), `renderAgdpDateStrip()` (cell mo/dow), `renderPartnerSidebar()` (date row)

### 6.4 Currency System (บรรทัด 9130)
```js
const FX = {
  THB: { rate: 1,        symbol: '฿', decimals: 0 },
  USD: { rate: 1/36.5,   symbol: '$', decimals: 2 },
  CNY: { rate: 1/5.05,   symbol: '¥', decimals: 2 },
  KRW: { rate: 36,       symbol: '₩', decimals: 0 },  // 🆕
};
```
`fmt(amountThb)` คำนวณและ format ตาม `state.currency`

🆕 **Auto-switch** (บรรทัด 9138): `LANG_TO_CURRENCY = { en:'USD', th:'THB', zh:'CNY', ko:'KRW' }` — สลับ currency อัตโนมัติเมื่อสลับภาษา (override ได้ด้วย currency switcher)

### 6.5 Calendar / Slot System
- **Available Programs calendar** ในหน้า Partner — รวม schedule จาก program + override slots, localized labels
- **Admin booking calendar** (ใน `admEditModal`)
- **Slot Manager** — auto-refresh ทุก 30 วินาที (`SLOT_REFRESH_INTERVAL_MS`)
- 🆕 **Schedule model: ISO-date based** — `admState.programs[].schedule.dates[]` (เดิม day-of-week pattern) · มี migration จาก format เก่า
- PCMS editor: 30-day date grid พร้อม weekend highlighting + quick-select buttons
- `seedDemoSlotBookings()` (บรรทัด 15809) สุ่มผู้จองเพื่อ demo เต็ม / ใกล้เต็ม / ว่าง

### 6.6 ENTITY_FIELDS (CRUD framework, บรรทัด 13301)
Schema-driven form builder · `openAdmEdit(entity, item)` อ่าน schema แล้ว render เป็น form อัตโนมัติ
- Entities: `partner · program · specialist · cert · booking · gateway · language · template · review`
- รองรับ field type: text, select, date, time, number, multi-lang text, partner-dependent select

### 6.7 Notification Templates (`TEMPLATE_LIBRARY`, บรรทัด 15004)
Email/SMS template ที่ละภาษา (en/th/zh/ko) ต่อประเภทเหตุการณ์ — มี preview · มี placeholder substitution

### 6.8 Partner Content CMS (PCMS, บรรทัด 8013)
Modal เดียวที่จัดการทุกอย่างของ partner เนื้อหา · **เปิดผ่านปุ่ม "📝 เนื้อหา" ใน Admin Programs page**

**6 Tab Panes** (ทั้งหมด i18n ครบ 4 ภาษา):
- **Video** — upload progress simulation · 3-min cap
- **Photo Gallery** — drag & reorder · set cover · remove
- **Storytelling** — 4 languages · Rich text mock · auto-translate button · per-language stats
- **Programs** — เพิ่ม/แก้/ลบ + multi-lang names + tier + ISO-date schedule
  - 🆕 ปุ่มชื่อว่า "✏ แก้ไขรายละเอียด" (เดิม "เพิ่มโปรแกรม")
  - 🆕 Modal title: "✏ แก้ไขรายละเอียดโปรแกรม"
  - 🆕 **Program Detail Drawer fields** (multi-lang): includes, excludes, cancellation policy, tips, venue → ผูกกับ `PROGRAM_DRAWER_DATA` (บรรทัด 18136) ที่ Partner page อ่านพร้อม EN fallback
  - 🗑 เอาออก: ฟิลด์ "Program นี้เหมาะกับใคร" (ไม่ได้ surface บน Partner page)
- **Certifications** — upload doc + expiry tracking
- **Specialists** — bio + langs + expertise

> 🗑 **Approval workflow ถูกถอด** — เดิม Partner save → `submitForReview()` → `admState.reviewQueue` → รอ Admin approve. ตอนนี้ partner save ตรงๆ ได้เลย (CMS scope บังคับผ่านการเข้าถึงผ่าน Admin Programs button)

### 6.9 Service Hour Computation (บรรทัด 12928)
`computeServiceStatus()` — รัน setInterval ทุก 60 วินาทีเพื่ออัปเดต status (เปิด/ปิด/เร็วๆ นี้)

### 6.10 INIT
ลำดับ bootstrap เมื่อ DOMContentLoaded:
1. `renderGrids()` (home cards) + register ใน re-render hook
2. `renderLangDropdown()` + `renderMobileLangs()`
3. `applyI18n()` + `updateLocalizedDates()`
4. `updateCheckoutTotal()` + `computeServiceStatus()` + interval
5. `renderAdmPartners()` + `renderAdmPrograms()` + `renderAdmBookings()` + register ใน re-render hook
6. `populateCheckoutCountry()` + `renderAdminUsers()`
7. `seedDemoSlotBookings()` (สุ่ม demo data)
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
- เน้นข้อความ: scoped permission บังคับใช้ที่ระดับ API + UI

### Admin Roles
| Role | สิทธิ์ |
|---|---|
| `super_admin` | ทุกอย่าง + Admin users management |
| `admin` | CRUD content + ops + system settings |
| `cs_agent` | จำกัด — รับเรื่องลูกค้า · ดูข้อมูล · ไม่แก้ไขโครงสร้าง |

> 🗑 **Approval workflows ถูกถอด**:
> - Partner Application 3-stage pipeline (4-eyes principle) — ยกเลิก
> - Content Review Queue — ยกเลิก (partner save ตรง · scope ผ่าน Admin entry point แทน)

---

## 8. Key User Flows

### Booking flow (Happy path) — ปรับใหม่
```
Home → Browse/Filter → Program card click → Partner detail
  → เลือกวันที่ใน date strip + Mini calendar
  → เลือก time slot + tier (Flex / Semi / Best) + guests
  → ดูใน sticky sidebar → Continue → Checkout
    → Fill contact · Choose guests · Optional tax invoice
    → Choose payment method · Choose notification channel
  → Confirm → Confirmation page (WLN-CM-XXXXXX)
    → Email sent · Calendar add · Directions · Driver tracking
```

> ❌ **หน้า Booking แยกถูกยกเลิก** — ทุกขั้นตอนการจองอยู่ใน Partner Detail แล้ว

### Content Edit flow (ใหม่ — ไม่มี review queue)
```
Admin Panel → Programs page → กดปุ่ม "📝 เนื้อหา" บน row
  → PCMS modal เปิด (scoped to that program's partner)
  → Auto-jump ไปที่ Programs tab + highlight target program card
  → แก้ไข Video/Photos/Story/Programs/Certs/Specialists
  → Save → reflect ลง admState ตรงๆ → live ทันที
```

### Review flow (Single-block)
```
Booking marked "completed" (by Partner)
  → Auto-email after 1 hour (in customer's language)
  → ลูกค้าให้คะแนน (single review block — เดิมเป็น 3-level)
  → Submit → 5% off next booking
  → Admin moderation (approve/reject)
  → Published on site
```

> 🗑 **3-level review (Partner/Program/Specialist) ถูก consolidate เป็น single-block**

---

## 9. Demo Constants & References

| ค่า | ใช้ที่ไหน |
|---|---|
| **Today** = 2026-05-13 | `TODAY` (บรรทัด 9154) |
| **FX rates** | THB=1, USD=1/36.5, CNY=1/5.05, KRW=36 (🆕) |
| **Auto currency switch** | en→USD · th→THB · zh→CNY · ko→KRW |
| **Booking window** | min 6 ชม. · max 60 วัน |
| **Slot auto-refresh** | 30 วินาที |
| **Service status refresh** | 60 วินาที |
| **Coverage banner timeout** | 6 วินาที |
| **Review email delay** | 1 ชั่วโมงหลัง service done |
| **Cancellation tiers** | Flex 24h · Semi 7d · Best non-refundable |
| **VAT** | 7% |
| **Review reward** | 5% off next booking |

---

## 10. ข้อสังเกตทางเทคนิค

### จุดแข็ง
- **Schema-driven CRUD** — เพิ่ม entity ใหม่ทำได้โดยเติม `ENTITY_FIELDS` แทบไม่ต้องเขียน UI
- **Plug-in i18n + re-render hook** — เพิ่มภาษาใหม่ = แค่ append `LANG_REGISTRY` + เติม dict; dynamic content รี-render อัตโนมัติ
- **Proxy-based pill labels** — `STATUS_PILLS` resolve ภาษาทุกครั้งที่อ่าน ไม่ต้อง re-bind
- **Multi-lang ระดับ field** — เช่น `programs[].names = { en, th, zh, ko }` และ `PROGRAM_DRAWER_DATA[programId][lang]`
- **Localized calendar** — `LOCALE_DATE` ครอบ EN/TH/ZH/KO รวม Buddhist Era

### ข้อจำกัด (เพราะเป็น prototype)
- ทุกอย่างอยู่ในไฟล์เดียว (ไม่มี build step, ไม่มี backend)
- Mock data hardcoded · ไม่มี persistence (refresh = reset)
- Admin password ไม่ตรวจสอบจริง (input อะไรก็ login ได้)
- Video player, Map, Payment gateway, Tax invoice export เป็น mock (alert / placeholder)
- ไม่มี route จริง — ใช้ `.page.active` toggle ใน DOM
- ไฟล์ขนาด ~1 MB · load ครั้งเดียวทุกหน้า (ไม่มี code-split)

### ตำแหน่งสำคัญสำหรับการ extend
- เพิ่ม **page** ใหม่: เพิ่ม `<section class="page" data-page="xxx">` + เรียก `showPage('xxx')`
- เพิ่ม **entity**: เติม `admState.<entity>[]` + `ENTITY_FIELDS.<entity>` + `renderAdm<Entity>()` + sidebar item
- เพิ่ม **ภาษา**: เติม `LANG_REGISTRY[]` + dict ใน `i18n` + `LOCALE_DATE[code]` + (ถ้ามี) field `<entity>.names.<lang>` + (option) `LANG_TO_CURRENCY[code]`
- เพิ่ม **modal**: ทำตาม pattern `<div class="modal-backdrop" id="xxx">...</div>` + `open/close` functions + ใช้ class `.open`
- เพิ่ม **payment method**: เติมใน `PAYMENT_LABELS` + `renderPaymentDetail()` + checkout selector
- เพิ่ม **dynamic content ที่ต้อง re-translate**: เรียก `registerI18nRerender(renderFn)` หลังประกาศ function

---

## 11. Changelog (สรุปการเปลี่ยนแปลงสำคัญ)

### Removed (ฟีเจอร์ที่ถูกถอด)
| รายการ | เหตุผล / หมายเหตุ |
|---|---|
| 🗑 **หน้า Booking แยก** | Merge เข้า Partner Detail (AGDP program cards) |
| 🗑 **Partner Sign in** (header / drawer / authModal) | Streamline flow — Partner เข้าถึง CMS ผ่าน Admin |
| 🗑 **Become a Partner** (header / drawer / partnerModal + apply JS) | ไม่ใช้ใน prototype |
| 🗑 **Admin "ใบสมัครพาร์ตเนอร์"** (3-stage pipeline + 4-eyes + pappModal) | ตัด feature ที่ไม่จำเป็นสำหรับ demo |
| 🗑 **Admin "ขออนุมัติเผยแพร่"** (reviewQueue + reviewDetailModal + submitForReview flow) | Partner save ตรงได้เลย — scope ผ่าน Admin entry point |
| 🗑 **PCMS Portal Pending banner** | Side effect ของการตัด reviewQueue |
| 🗑 **3-level review** (Partner/Program/Specialist แยก) | Consolidate เป็น single-block reviews |
| 🗑 **"Program นี้เหมาะกับใคร"** field | ไม่ surface บน Partner page |
| 🗑 **PCI DSS references** (checkout note, footer copyright, compliance banner) | uncommitted — simplify copy |
| 🗑 **Receipt / Confirmation page sections** (early cleanup) | Cleaner UX |

### Added / Refactored
| รายการ | รายละเอียด |
|---|---|
| 🆕 **CMS access จาก Programs page** | ปุ่ม "📝 เนื้อหา" บน Programs table row → เปิด PCMS · jump ไป Programs tab · highlight target |
| 🆕 **Partner filter** | Programs page + Specialists page (เอา language filter ที่ไม่ใช้ออก) |
| 🆕 **PROGRAM_DRAWER_DATA** | multi-lang per-program drawer (includes/excludes/cancellation/tips/venue) — แก้ใน PCMS · แสดงบน Partner page พร้อม EN fallback |
| 🆕 **ISO-date schedule** | เปลี่ยนจาก day-of-week pattern → specific dates · มี migration · PCMS แสดงเป็น 30-day grid พร้อม weekend highlight |
| 🆕 **LOCALE_DATE** | ทำ calendar / date strip ในหน้า Partner ให้รองรับ EN/TH/ZH/KO (จากเดิม hardcode ภาษาไทย) |
| 🆕 **`t()` helper + registerI18nRerender()** | สำหรับ JS-rendered template + auto re-render เมื่อสลับภาษา |
| 🆕 **STATUS_PILLS / BOOKING_STATUS_PILLS** → Proxy | resolve text ผ่าน `t()` ทุก access |
| 🆕 **KRW currency + LANG_TO_CURRENCY auto-switch** | ko→KRW (rate 36) · auto-switch ตามภาษา |
| 🆕 **Massive i18n rollout** | Home filters/footer/cards · Partner Detail + booking sidebar + AGDP cards · Checkout summary/payment · Confirmation hero/driver · Admin nav/topbar/dashboard/partners/programs/bookings/status pills · PCMS shell + inner panes (6) · Admin Sign In · Cancel/Offer modals · Confirmation notification toggle + Booking Flow banner |
| 🆕 **`offerDetailsModal`** | เปิดจาก Checkout "Read more" — 10 included items |
| 🆕 **Auto-sync story tab + email-lang chip** | Re-click เมื่อ `state.lang` เปลี่ยน |
| 🆕 **`switchStoryTab()` scoping** | Limit ให้ไม่ bleed ไป PCMS/admin tab groups ที่ใช้ class `.story-tab` ร่วมกัน |

---

_เอกสารนี้สร้างจากการอ่านโค้ดทั้งไฟล์ · อัปเดต 2026-05-26 หลังจาก i18n rollout, removal ของ Partner Sign in / Become a Partner / Application pipeline / Review Queue, และการปรับ PCMS-Partner page sync — แจ้งได้ทุกเมื่อให้อัปเดต_
