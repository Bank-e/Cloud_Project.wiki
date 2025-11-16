**ช่วงเวลาที่ดำเนินการ :** ตั้งแต่ 27 ตุลาคม 2568 จนถึง 25 พฤศจิกายน 2568

**Initial Architecture Diagram:**
\<img alt="image" src="[https://github.com/Bank-e/Cloud\_Project/blob/main/Wiki%20resource/Architecture%20Diagram%20V.3.jpg?raw=true] (https://github.com/Bank-e/Cloud_Project/blob/main/Wiki%20resource/Architecture%20Diagram%20V.3.jpg?raw=true)" /\> 

**S – Situation (สถานการณ์)**

หลังจาก Checkpoint 2, ระบบ **Reservation System** และ **Membership System** สามารถทำงานได้แบบ End-to-End แล้ว (Frontend ↔ API ↔ Database)

ณ ตอนนี้ โปรเจกต์ยังขาดระบบหลักส่วนสุดท้ายตาม Proposal คือ **POS System** และยังไม่ได้ดำเนินการทดสอบระบบในภาพรวม หรือจัดทำเอกสารสำหรับส่งมอบ

**Pain Points**

  * ระบบ POS ยังไม่ถูกพัฒนา → พนักงานรับออเดอร์, คิดเงิน, หรือจัดการสต็อกผ่านระบบไม่ได้
  * 3 ระบบยังไม่เชื่อมโยงกันสมบูรณ์ → การขาย (POS) ไม่ได้อัปเดตแต้ม (Membership) หรือตัดสต็อก (Inventory)
  * ยังไม่มีการทดสอบระบบ (Testing) → ระบบอาจมี Bug และไม่มั่นใจในคุณภาพเมื่อใช้งานจริง
  * ขาดเอกสารประกอบการติดตั้ง (Installation Guide) → ส่งมอบงานและให้ผู้อื่นติดตั้งใช้งานต่อไม่ได้

**T – Task (เป้าหมาย)**

  * **POS System:**
      * พัฒนา Frontend (หน้าจอรับออเดอร์, คิดเงิน) และ Backend (API) ให้เสร็จสมบูรณ์
  * **Integration & Testing:**
      * เชื่อม 3 ระบบ (Reservation, Membership, POS) ให้ทำงานร่วมกันอย่างไร้รอยต่อ
      * เขียน Unit Test และ Integration Test ตาม Flow การใช้งานจริง
  * **Documentation:**
      * จัดทำเอกสาร Installation Guide สำหรับการ Deploy ระบบขึ้น AWS

**KPI**

  * ระบบ POS ใช้งานได้จริง (รับออเดอร์, ตัดสต็อก, อัปเดตยอดขาย, สะสมแต้ม)
  * Unit Test ผ่านอย่างน้อย 80% ของฟังก์ชันหลัก
  * Integration Test ผ่าน 100% สำหรับ Flow หลัก (จอง → สั่งอาหาร → จ่ายเงิน → ได้แต้ม)
  * มีเอกสาร Installation Guide ที่ชัดเจน ทำตามได้จริง

**A – Action (การลงมือทำ)**

1.  **POS Development (Frontend & Backend)**

      * **Frontend (HTML + CSS + JS):**
          * พัฒนา UI หน้าจอ POS สำหรับพนักงาน (หน้าเลือกสินค้า, ตะกร้า, หน้าชำระเงิน)
          * Handle Interaction การกดสั่ง, การใช้โปรโมชั่น, การชำระเงิน
          * เรียก API (fetch()) สำหรับการสร้างออเดอร์และอัปเดตสต็อก
      * **Backend (API Gateway + Lambda):**
          * สร้าง API Endpoints สำหรับ `POST /orders`, `GET /sales-report`
          * เขียน Logic การอัปเดต DynamoDB (Orders, Sales, Products Tables)
          * เชื่อม Logic การอัปเดตแต้มสะสม (Customers Table) เมื่อชำระเงิน

2.  **System Testing**

      * **Unit Test:**
          * เขียน Test Case (เช่น Jest, PyTest) สำหรับ Lambda Function (เช่น Logic คำนวณเงิน, คำนวณแต้ม, ตรวจสอบสต็อก)
      * **Integration Test:**
          * ทดสอบ Flow การทำงานจริงแบบ End-to-End: "ลูกค้าจองคิว" → "พนักงานรับออเดอร์ (POS)" → "คิดเงิน" → "ระบบตัดสต็อก" → "ลูกค้าได้แต้ม"
          * ตรวจสอบว่าข้อมูลใน DynamoDB ทุก Table (Reservations, Orders, Sales, Customers, Products) อัปเดตถูกต้อง

3.  **Documentation & Deployment Prep**

      * **Security:**
          * ติดตั้ง AWS WAF (Web Application Firewall) ที่ API Gateway เพื่อป้องกันการโจมตีเบื้องต้น
          * ตรวจสอบสิทธิ์ (Authorization) ของ API ทุกเส้นทาง (เช่น พนักงานเท่านั้นที่เข้าถึง POS API ได้)
      * **Documentation:**
          * เขียนเอกสาร README.md หรือ Wiki อธิบายขั้นตอนการ Deploy ระบบทั้งหมด (การตั้งค่า S3, Lambda, API Gateway, DynamoDB)

**R – Result (ผลลบัพธ์)**

  * ระบบ "Cat Excalibur" เสร็จสมบูรณ์ (GA) ครบถ้วนทั้ง 3 ระบบหลัก (Reservation, Membership, POS)
  * ระบบผ่านการทดสอบ Unit Test และ Integration Test ตามเกณฑ์ที่กำหนด
  * มีเอกสาร Installation Guide และเอกสารประกอบโครงการครบถ้วน พร้อมสำหรับการส่งมอบ
  * ระบบมีความปลอดภัยเบื้องต้น (มี WAF และ Authorization) และพร้อมใช้งานจริง