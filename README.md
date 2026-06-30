# แบบฟอร์มการบันทึก — Netlify + Google Sheets

## โครงสร้างไฟล์
```
netlify-app/
  netlify.toml              ตั้งค่า Netlify (redirect /api/submit ไปยัง function)
  package.json                dependency: googleapis
  netlify/functions/
    submit.js                 Netlify Function รับข้อมูลแล้วเขียนลง Google Sheet
  public/
    index.html                 หน้าฟอร์ม
    style.css                   สไตล์
    app.js                       ตรรกะฟอร์ม
```

## ตัวแปรสภาพแวดล้อม (Environment variables) ที่ต้องตั้งบน Netlify
| ชื่อตัวแปร | ค่า |
|---|---|
| `GOOGLE_SERVICE_ACCOUNT_JSON` | เนื้อหาทั้งหมดของไฟล์ JSON key ของ Service Account (วางเป็นข้อความ JSON บรรทัดเดียว) |
| `GOOGLE_SHEET_ID` | ID ของ Google Sheet (ดูได้จาก URL ของชีต) |
| `GOOGLE_SHEET_NAME` | ชื่อแท็บในชีต (ค่าเริ่มต้น: คำตอบฟอร์ม) |

วิธีหา ID และวิธีสร้าง Service Account ดูในคู่มือ "คู่มือ_ตั้งค่า_GoogleSheets.docx" ที่แนบมาด้วย

ขั้นตอน deploy ขึ้น Netlify ดูในคู่มือ "คู่มือ_Deploy_Netlify.docx"

## ข้อจำกัด
- ต้องมี Google Cloud project และ Service Account ก่อนใช้งานได้ (ทำตามคู่มือที่แนบ)
- Google Sheets API มีโควต้าการเขียน 60 ครั้ง/นาที/ผู้ใช้ ซึ่งเพียงพอสำหรับงานบันทึกข้อมูลทั่วไป
- ไม่มีปุ่มดาวน์โหลด CSV ในตัวฟอร์มอีกต่อไป เพราะข้อมูลอยู่ใน Google Sheet โดยตรงอยู่แล้ว เปิดดู/ส่งออกเป็น Excel ได้จาก Google Sheets เอง (File > Download > Microsoft Excel)
