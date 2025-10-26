ช่วงเวลาที่ดําเนินการ : ตั้งแต 21 กันยายน 2568 จนถึง 26 ตุลาคม 2568

***

_*Initial Architecture Diagram:*_
<img alt="image" src="https://github.com/Bank-e/Cloud_Project/blob/main/Wiki%20resource/Architecture%20Diagram%20V.2.jpg?raw=true" />

***

### _*S – Situation (สถานการณ์)*_

ระบบยังอยู่ในช่วงต้นของการพัฒนา โดยมี 3 ระบบหลักที่ต้องพัฒนาให้เชื่อมถึงกันอย่างใช้งานได้จริง

- Reservation System (จองคิวลูกค้า)
- POS System (Point of Sale)
- Membership System (สมาชิก)

**Pain Points**
- UI ออกแบบเสร็จแล้ว แต่ ยังไม่มีโค้ด Frontend จริง → ยังทดสอบ UX ไม่ได้
- Backend ยังไม่เริ่ม → ไม่มี API ให้ Frontend เรียก
- DynamoDB ยังไม่ถูกใช้งานจริง → ไม่มีข้อมูลทดสอบในระบบ


***


### _*T – Task (เป้าหมาย)*_

- *Frontend*:
> พัฒนา HTML + CSS + JavaScript ครบทุกหน้า ตาม UI ที่ออกแบบไว้

> ให้สามารถคลิกได้จริง, มีการ Validations, และส่งข้อมูลด้วย API

- *Backend*:
> สร้างฐานข้อมูลบน DynamoDB สำหรับ 3 ระบบ (Reservation, POS, Membership)

> สร้าง API (REST API) เพื่อ เชื่อม Frontend ↔ Database

**KPI**
- Frontend เสร็จ 100% ของหน้าที่อยู่ใน UI ใช้งานได้จริง และรองรับ Event/Validation
- Backend: DynamoDB Table + API เชื่อมครบทุก Flow หลัก (จองคิว / ซื้อสินค้า / สมาชิก)
- Prototype: ใช้งาน Flow ต่อเนื่องได้ (จากหน้า → API → DB → แสดงผลกลับมาได้)


***


### _*A – Action (การลงมือทำ)*_

**1. Frontend Development (HTML + CSS + JS)**
- พัฒนา UI ตาม Mockup → แปลงเป็นโค้ด
- ใช้โฟลเดอร์แยกชัดเจน เช่น /pages, /css, /js, /components
- Handle Interaction
- เรียก API ผ่าน fetch() (REST API)

**2. Backend Development**
- Database – DynamoDB
> ใช้ Table ที่ออกแบบไว้ (Reservations, Customers, Order, Products ฯลฯ)

> ใส่ Schema/PK/SK ตาม Query Pattern

- API Layer

> AWS API Gateway + Lambda (Node.js / Python)

**3. Integration**
- Frontend ส่งข้อมูล → REST API
- API เขียน/อ่านจาก DynamoDB
- แสดงผลกลับบนหน้า UI


***


### _*R – Result (ผลลัพธ์)*_

- Prototype เวอร์ชันแรกใช้งานได้ครบทั้ง 3 ระบบ
- Frontend พร้อมทดสอบ UX จริง
- Backend พร้อมต่อยอดไปสู่ Production Logic
- ระบบเริ่ม End-to-End ได้จริงครั้งแรก (ไม่ใช่แค่ Mockup หรือแค่ Table/Diagram)