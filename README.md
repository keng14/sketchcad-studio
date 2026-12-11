# SketchCAD Studio

เว็บแอปแปลงภาพสเกตแปลนบ้านด้วยมือ ให้เป็นแบบ CAD (DXF) และ PDF ตามสเกล ทำงานในเบราว์เซอร์ทั้งหมด ไฟล์เดียว (`index.html`)

Turn a floor-plan photo, CAD screenshot, or PDF page into an editable drawing. SketchCAD Studio runs in the browser from `index.html`.

## ใช้งาน / Use
- เปิด `index.html` ในเบราว์เซอร์ หรือเปิดผ่าน GitHub Pages ของ repo นี้
- อัปโหลดรูปสเกต → ปรับภาพให้ตรง → Auto-Trace → ตั้งสเกลจากระยะผนัง 1 ด้าน → แก้ไข → Export .DXF / PDF
- Open `index.html` in a browser. Choose Thai or English, read the quick guide, and pick m, cm, mm, or ft before entering the editor. For phone or tablet access through a URL, serve the folder on a static web host.
- Upload a photo or PDF, or paste a CAD screenshot with Ctrl+V. For a PDF, choose the page in the crop dialog.
- Choose **Hand sketch** for faint pencil or broken strokes. Choose **CAD image / PDF** for digital plans, including dark screenshots. **CAD / PDF (black ink only)** is useful when the walls are black and the dimensions are colored.
- Drag a crop around the plan to exclude toolbars, borders, and title blocks. For a tilted photo, adjust the four corners to straighten the sheet.
- Run **Auto-Trace**, then enter a known overall plan width, overall depth, or selected wall length in **Calibrate Scale**. Enter only the distance that corresponds to the chosen reference. Use the editor to correct walls and openings. Select a door or window to enter its width and offset from the start of its wall.
- To draw a missing floor, open **Interior and exterior floors**, choose **Draw floor**, choose the floor type, and tap or click each corner in order. Choose **Create floor** to close the boundary. Manual floors appear in 3D and export as closed outlines on layer `A-FLOOR`. On touchscreens, pinch to zoom and drag with two fingers to pan.
- Tap a panel heading to expand or collapse it. Close the full properties panel to give the plan more space, then use the panel button on the main bar to reopen it.
- Choose **2-point scale** and tap both ends of a known distance on the underlay. Enter the actual length and unit to calibrate the whole plan.
- **Check walls** highlights nearby disconnected wall ends and lists room labels outside closed room boundaries. Review each suggestion. **Connect this gap** changes only the highlighted pair. Export review also offers **Continue export**.
- Select a door and choose **Single swing**, **Double swing**, or **Sliding door**. The style is saved with the project and used in 2D, 3D, DXF, and PDF.
- Select a door or window to set its opening height for 3D. Windows also have a sill height measured from the floor. Both fields use the selected display unit. Clear a field to use its default.

## ความสามารถ / Features
- Auto-Trace ฝั่งเบราว์เซอร์ (ไม่ต้องมี key): ผนังตรง เฉียง และโค้ง ช่องประตูพร้อมเส้นวงสวิง หน้าต่างเส้นบางคู่
- DXF R12 หน่วย มม. แยกเลเยอร์ A-WALL / A-DOOR / A-WIND / A-DIM / A-AREA / A-TEXT รองรับข้อความไทย
- PDF ตามสเกล A4/A3 แนวตั้งหรือแนวนอน, 1:25 / 1:50 / 1:100 / 1:200 หรือพอดีหน้า พร้อมสเกลบาร์ (พิมพ์ที่ 100%)
- Scaled A4/A3 PDF with portrait, landscape, or automatic orientation. Choose 1:25, 1:50, 1:100, 1:200, or automatic fit. Print at **Actual size (100%)** to preserve scale.
- บันทึก/เปิดไฟล์โปรเจกต์ `.sketchcad.json` และเก็บงานล่าสุดในเบราว์เซอร์อัตโนมัติ
- มุมมอง 3D พร้อมแสงเงา (three.js), หน้าจอเลือกภาษา TH/EN และแนะนำการใช้งาน

## ข้อจำกัดของเวอร์ชันเว็บนี้ / Limits of this hosted version
- ปุ่ม "คลาวด์" (เก็บ/แชร์โปรเจกต์ออนไลน์) และการให้ Claude อ่านชื่อห้อง/ตัวเลขระยะ ใช้ได้เฉพาะเวอร์ชัน Claude artifact ในเวอร์ชันนี้ให้ใช้ปุ่ม "บันทึก" เป็นไฟล์ และใส่ Gemini API key (ไม่บังคับ) ถ้าต้องการให้ AI อ่านตัวหนังสือ
- The Cloud button and Claude text reading work only in the Claude artifact version. Here, save to a file, and optionally add a Gemini API key for text reading.
- ต้องต่ออินเทอร์เน็ตเพื่อโหลด Tailwind, three.js, PDF.js และ jsPDF จาก CDN
- Tracing works from pixels, including when the PDF itself contains vector geometry. Check the results against the original before exporting. The browser loads Tailwind, three.js, PDF.js, and jsPDF from a CDN.

## เว็บ / Live site
https://keng14.github.io/sketchcad-studio/ (GitHub Pages, deploy from the main branch: every push updates the site)

## ส่งออกโมเดล 3D / Export a 3D model

- เลือก **OBJ** สำหรับ Blender หรือ 3ds Max และ **DAE** สำหรับ SketchUp แล้วกด **ดาวน์โหลดโมเดล 3D**
- ไฟล์เป็นเมชแยกตามชิ้นงาน เช่น ผนัง ประตู กระจก กรอบหน้าต่าง และพื้น พิกัดเป็นเมตรและใช้แกน Z ขึ้น
- ใน Blender เลือก File → Import → Wavefront (.obj) ตั้ง Forward เป็น Y และ Up เป็น Z ใน 3ds Max ให้ตั้งการนำเข้าให้สอดคล้องกับเมตรและแกน Z ขึ้น
- ใน SketchUp ใช้ File → Import และเลือก COLLADA (.dae) ซึ่งมีหน่วยเมตรระบุในไฟล์
