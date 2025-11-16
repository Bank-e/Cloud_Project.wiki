### **CS361 Final**

**Piyachat Salangsing - 6609650061** edited this page just now · 1 revision

**ช่วงเวลาที่ดำเนินการ :** ตั้งแต่ 27 ตุลาคม 2568 จนถึง 25 พฤศจิกายน 2568 (โดยประมาณ)

**Initial Architecture Diagram:** [Image]

---

### S – Situation (สถานการณ์)

หลังจาก Checkpoint 2 เราได้ Prototype ที่ทำงานได้ครบวงจรสำหรับ **ระบบจองคิว (Reservation System)** และ **ระบบสมาชิก (Membership System)** แล้ว โดย Frontend (HTML/JS/CSS), Backend (Lambda/API Gateway) และ Database (DynamoDB) สามารถสื่อสารกันได้แบบ End-to-End

อย่างไรก็ตาม โปรเจกต์ "Cat Excalibur" ยังขาดองค์ประกอบหลักส่วนสุดท้ายตามที่ระบุไว้ใน Proposal นั่นคือ **ระบบขายหน้าร้าน (POS System)** และยังไม่ได้ดำเนินการทดสอบระบบอย่างเป็นทางการ รวมถึงการจัดทำเอกสารสำคัญสำหรับการส่งมอบโครงการ

**Pain Points (ณ จุดเริ่มต้นของเฟสนี้):**

* พนักงานยังไม่สามารถรับออเดอร์, คิดเงิน, หรือจัดการโต๊ะผ่านระบบได้
* ระบบยังไม่มีการเชื่อมโยงการขายเข้ากับสต็อกสินค้า (Products Table) หรือการสะสมแต้ม (Customers Table)
* ระบบยังไม่ผ่านการทดสอบ Unit Test และ Integration Test ตามเกณฑ์ (Success Criteria) ที่ตั้งไว้
* ระบบยังขาดการปรับปรุงด้านความปลอดภัยและความน่าเชื่อถือตามข้อเสนอแนะใน Well-Architected Analysis (เช่น ขาด WAF, RDS ไม่เป็น Multi-AZ)
* ยังไม่มีเอกสารคู่มือการติดตั้ง (Installation Guide) ที่จำเป็นต่อการส่งมอบงาน

---

### T – Task (เป้าหมาย)

เป้าหมายหลักของเฟสนี้คือการ "ปิดโปรเจกต์" โดยการพัฒนาระบบ POS ให้เสร็จสมบูรณ์, ทำการทดสอบระบบทั้งหมด, ปรับปรุงคุณภาพระบบตาม Well-Architected Framework, และจัดทำเอกสารประกอบโครงการให้ครบถ้วน

**KPI (เกณฑ์ชี้วัดความสำเร็จ):**

1.  **POS System:** ระบบ POS ใช้งานได้จริง พนักงานสามารถรับออเดอร์, คิดเงิน, และระบบสามารถตัดสต็อกสินค้าและอัปเดตยอดขาย (Sales Table) ได้อัตโนมัติ
2.  **Integration:** ระบบทั้ง 3 (Reservation, Membership, POS) ทำงานร่วมกันได้อย่างไร้รอยต่อ (เช่น ลูกค้าที่จองมา สามารถใช้สิทธิ์สมาชิกตอนคิดเงินผ่าน POS ได้)
3.  **Testing:** Unit Test ผ่านเกณฑ์อย่างน้อย 80% ของฟังก์ชันหลัก และ Integration Test ผ่าน 100% สำหรับ Flow การใช้งานหลัก (เช่น สมัคร → จอง → สั่งอาหาร → จ่ายเงิน → ได้แต้ม)
4.  **Quality/Security:** ระบบมีการยืนยันตัวตน (Authentication) และกำหนดสิทธิ์ (Authorization) พื้นฐาน และมีการติดตั้ง AWS WAF เพื่อป้องกันการโจมตีเบื้องต้น
5.  **Documentation:** มีเอกสาร Installation Guide ที่อธิบายขั้นตอนการ Deploy ระบบบน AWS ได้

---

### A – Action (การลงมือทำ)

**1. พัฒนาระบบ POS (Frontend & Backend)**

* **Frontend (UI):**
    * พัฒนาหน้าจอ POS (Tablet/PC) สำหรับพนักงาน
    * สร้าง UI สำหรับการเลือกสินค้า (จาก Products Table), การรับออเดอร์, และหน้าจอชำระเงิน (Checkout)
* **Backend (API Gateway + Lambda):**
    * สร้าง API Endpoints สำหรับ:
        * `POST /orders`: สร้างออเดอร์ใหม่ (บันทึกลง Order Table และ Sales Table)
        * `PUT /products/{id}/stock`: อัปเดตสต็อกสินค้าหลังการขาย
        * `PUT /customers/{id}/points`: อัปเดตแต้มสะสมให้สมาชิกหลังการชำระเงิน
    * เชื่อมโยง Logic การคิดเงินกับการตรวจสอบโปรโมชั่น (RewardsPromotions Table)

**2. การทดสอบระบบ (Testing)**

* **Unit Test:**
    * เขียน Test Case (เช่น Jest, PyTest) สำหรับ Lambda Function หลักๆ เพื่อทดสอบ Logic การคำนวณ (เช่น คำนวณราคาสุทธิ, คำนวณแต้ม)
* **Integration Test:**
    * ทดสอบ Flow การทำงานจริงแบบ End-to-End โดยจำลองสถานการณ์:
        1.  ลูกค้า (Customer) สมัครสมาชิก
        2.  ลูกค้าจองคิว (Reservation) ผ่านหน้าเว็บ
        3.  ลูกค้ามาถึงร้าน พนักงานเช็กอิน
        4.  พนักงานรับออเดอร์ผ่าน POS (สร้าง Order)
        5.  พนักงานคิดเงิน (สร้าง Sale, อัปเดต Stock, อัปเดต Points)
        6.  ลูกค้าตรวจสอบแต้มที่เพิ่มขึ้นในหน้าโปรไฟล์

**3. การปรับปรุงคุณภาพและความปลอดภัย (Hardening)**

* **Security:**
    * ติดตั้ง **AWS WAF (Web Application Firewall)** ที่หน้า API Gateway เพื่อป้องกันการโจมตีพื้นฐาน (XSS, SQL Injection) ตามจุดอ่อนที่วิเคราะห์ไว้
    * ตรวจสอบว่า API ทุกเส้นที่ต้องใช้สิทธิ์ (เช่น POS, Admin) มีการตรวจสอบ JWT Token จาก Cognito อย่างเข้มงวด
* **Reliability:**
    * (ถ้ามี RDS) ตั้งค่า **RDS Multi-AZ Deployment** เพื่อให้มี Standby Database หากเกิดปัญหากับ AZ หลัก (ตามจุดอ่อนที่วิเคราะห์ไว้)
* **Authentication:**
    * ตรวจสอบ Flow การ Login/Register ของ Cognito ให้สมบูรณ์

**4. การจัดทำเอกสาร (Documentation)**

* สร้างเอกสาร **Installation Guide** (เช่น README.md หรือ Wiki)
    * อธิบายขั้นตอนการ Deploy Frontend (เช่น S3 Static Hosting, CloudFront)
    * อธิบายขั้นตอนการ Deploy Backend (เช่น การสร้าง Lambda Functions, การตั้งค่า API Gateway, การสร้าง DynamoDB Tables)
    * อธิบายตัวแปร Environment ที่จำเป็น (เช่น API Endpoint URL, Cognito User Pool ID)
* จัดทำ **System Design Document** สรุป Userflow และความสัมพันธ์ของโมดูลทั้งหมด

---

### R – Result (ผลลัพธ์)

1.  **ระบบ "Cat Excalibur" เสร็จสมบูรณ์ (GA - General Availability)** ครบถ้วนทั้ง 3 ระบบหลัก (Reservation, Membership, และ POS)
2.  ระบบผ่านการทดสอบ Unit Test และ Integration Test ตาม Success Criteria ที่กำหนดไว้ใน Proposal
3.  ระบบมีความปลอดภัย (Security) และความน่าเชื่อถือ (Reliability) ที่สูงขึ้น โดยมีการแก้ไขจุดอ่อนที่พบใน Well-Architected Analysis (เช่น มี WAF, มี Multi-AZ)
4.  มีเอกสาร Installation Guide และเอกสารประกอบโครงการครบถ้วน พร้อมสำหรับการส่งมอบงาน Final Project