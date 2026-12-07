# SketchCAD Studio

เว็บแอปแปลงภาพสเกตแปลนบ้านด้วยมือ ให้เป็นแบบ CAD (DXF) และ PDF ตามสเกล ทำงานในเบราว์เซอร์ทั้งหมด ไฟล์เดียว (`index.html`)

Turn a hand-drawn floor-plan sketch into a CAD drawing (DXF) and a to-scale PDF. Runs fully in the browser from a single `index.html`.

## ใช้งาน / Use
- เปิด `index.html` ในเบราว์เซอร์ หรือเปิดผ่าน GitHub Pages ของ repo นี้
- อัปโหลดรูปสเกต → ปรับภาพให้ตรง → Auto-Trace → ตั้งสเกลจากระยะผนัง 1 ด้าน → แก้ไข → Export .DXF / PDF
- Open `index.html`, or the GitHub Pages site. Upload a sketch, straighten it, Auto-Trace, set the scale from one known wall length, edit, then export DXF or PDF.

## ความสามารถ / Features
- Auto-Trace ฝั่งเบราว์เซอร์ (ไม่ต้องมี key): ผนังตรง เฉียง และโค้ง ช่องประตูพร้อมเส้นวงสวิง หน้าต่างเส้นบางคู่
- DXF R12 หน่วย มม. แยกเลเยอร์ A-WALL / A-DOOR / A-WIND / A-DIM / A-AREA / A-TEXT รองรับข้อความไทย
- PDF ตามสเกล A4/A3, 1:50 / 1:100 / 1:200 หรือพอดีหน้า พร้อม scale bar (พิมพ์ที่ 100%)
- บันทึก/เปิดไฟล์โปรเจกต์ `.sketchcad.json` และเก็บงานล่าสุดในเบราว์เซอร์อัตโนมัติ
- มุมมอง 3D พร้อมแสงเงา (three.js), หน้าจอเลือกภาษา TH/EN และแนะนำการใช้งาน

## ข้อจำกัดของเวอร์ชันเว็บนี้ / Limits of this hosted version
- ปุ่ม "คลาวด์" (เก็บ/แชร์โปรเจกต์ออนไลน์) และการให้ Claude อ่านชื่อห้อง/ตัวเลขระยะ ใช้ได้เฉพาะเวอร์ชัน Claude artifact ในเวอร์ชันนี้ให้ใช้ปุ่ม "บันทึก" เป็นไฟล์ และใส่ Gemini API key (ไม่บังคับ) ถ้าต้องการให้ AI อ่านตัวหนังสือ
- The Cloud button and Claude text reading work only in the Claude artifact version. Here, save to a file, and optionally add a Gemini API key for text reading.
- ต้องต่ออินเทอร์เน็ตเพื่อโหลด Tailwind, three.js และ jsPDF จาก CDN

## เปิด GitHub Pages
Settings → Pages → Source: **GitHub Actions**. (Pages on a private repo needs a paid GitHub plan; otherwise make the repo public.)
