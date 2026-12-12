BEEF CUTS MASTER 3D v3.0

ไฟล์ติดตั้ง/ใช้งาน
- index.html: แอปหลัก
- manifest.json, sw.js, icon-192.png, icon-512.png: ไฟล์ PWA

สิ่งที่ปรับใน v3.0
1. แยก Commercial Cut Catalog (48 รายการ) ออกจาก Anatomical Muscle Registry
2. เพิ่ม CUT_MUSCLE_RELATIONSHIPS รองรับความสัมพันธ์หนึ่งต่อหลาย, หลายต่อหนึ่ง และ partial component
3. เพิ่มสถานะคุณภาพข้อมูลในหน้ารายละเอียด เพื่อไม่แสดง mapping ที่ยังไม่ตรวจสอบว่าเป็นข้อเท็จจริงยืนยันแล้ว
4. เปลี่ยน cache version เพื่อให้ PWA ดึงไฟล์รุ่นใหม่

ข้อจำกัดที่ระบุอย่างตรงไปตรงมา
- โมเดล 3D ปัจจุบันยังเป็น procedural cut-location proxies ไม่ใช่ mesh กล้ามเนื้อจริงที่แยกชิ้นตาม anatomy
- หน้าตัดปัจจุบันเป็นภาพจำลองจาก Canvas ไม่ใช่ภาพถ่ายหน้าตัดจริงหรือ segmentation mask
- anatomical mappings ที่เพิ่มในรุ่นนี้เป็น candidate mappings และต้องตรวจสอบกับมาตรฐานการตัด/แหล่งอ้างอิงก่อนยืนยัน
- ต้องเชื่อมต่ออินเทอร์เน็ตสำหรับ CDN ของ Three.js, Tailwind, Lucide และ Google Fonts ในการเปิดใช้งานครั้งแรก

วิธีใช้งาน
เปิด index.html ผ่านเว็บเซิร์ฟเวอร์หรือ GitHub Pages เพื่อให้ PWA และ Service Worker ทำงานได้ครบ ไม่แนะนำเปิดเป็น file:// โดยตรง
