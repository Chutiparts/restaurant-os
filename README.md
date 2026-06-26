# 🍽️ AI Restaurant OS — Pro Core (เดโม)

**POS Lite + Restaurant OpsBrief + AI Daily Brief** สำหรับร้านอาหารเล็ก-กลางไทย
ทดแทน POS เก่าที่คิดเงินได้อย่างเดียว + เพิ่มสิ่งที่ POS เดิมไม่มี: AI ช่วยเจ้าของร้านและพนักงาน

> เว็บ static (HTML + JS + localStorage) ไม่มี backend · **ข้อมูลสมมติทั้งหมด**
> **Demo นี้เป็นระบบ POS Lite + Restaurant OpsBrief · ยังไม่เชื่อม payment/delivery/hardware จริง และยังไม่ใช่บัญชี/ใบกำกับภาษีเต็มรูปแบบ**

## สถาปัตยกรรม — Pro Core เดียว + Feature Flags
codebase เดียว · **plan switcher Lite / Standard / Pro** (มุมซ้ายบน) → เมนู/ฟีเจอร์เปิด-ปิดตาม config
ไม่แยกเป็นคนละ codebase

| Plan | ได้อะไร |
|---|---|
| **Lite** | Dashboard · POS · Tables · Billing · Menu · Owner Brief · Feedback |
| **Standard** | + Orders/Kitchen · Reservations · Order Follow-up · Stock Lite · Tasks · Customers · **AI Bill Check** · Audit |
| **Pro** | + Purchase List · Reports · Knowledge Base · **AI Staff Coach** · **AI Onboarding** · Export CSV · Advanced Owner Brief |

## 4 จุดต่างจาก POS ทั่วไป
1. **AI Owner Daily Brief** — สรุปงานร้านเป็นภาษาคน + ดันเมนูขายดี
2. **AI Bill Check** — ตรวจบิลก่อนปิด (ไม่มีเครื่องดื่ม / ส่วนลดสูง / อาหารเผ็ด→เสนอน้ำเย็น)
3. **AI Staff Coach** — mock chat ถามขั้นตอนงาน (เปิด/ปิดร้าน, ออกบิล, จองโต๊ะ)
4. **AI Onboarding Checklist** — สำหรับพนักงานใหม่

## POS Flow
เปิดบิล (draft) → เลือกโต๊ะ/Walk-in → แตะเมนู → +/− จำนวน → โน้ต (ไม่เผ็ด/ไม่ใส่ผัก) → ส่วนลด/service → เลือกวิธีชำระ → ปิดบิล → พิมพ์บิล (print view) · ยกเลิกบิลมี confirm

## โครงสร้าง
```
index.html          ← แอปทั้งหมด (18 เมนู + plan switcher + POS + 4 AI)
restaurant-data.js  ← ข้อมูลสมมติ: 80 เมนู, 20 โต๊ะ, 40 บิล, 122 lines, 20 จอง, 20 follow-up, 80 stock, 25 purchase, 40 task, 30 ลูกค้า, 40 audit
vercel.json
```

## Mobile
sidebar → drawer · ตาราง → card · POS ใช้บนมือถือได้ · ปุ่มใหญ่ · input 16px

## Deploy
static — import เข้า Vercel (Framework = **Other**) ได้ทันที

## Hard Rules (ไม่เคลม v1)
ไม่เชื่อม Wongnai/LINE MAN/Grab/payment/PromptPay/printer/EDC จริง · ไม่ทำใบกำกับภาษี/e-Tax/สรรพากร · ไม่ตัด stock ตามสูตร ERP

— ChutiBenz / AI Partner OS for SME
