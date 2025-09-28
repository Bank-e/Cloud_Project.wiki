ช่วงเวลาที่ดําเนินการ : 
ตั้งแต่ 25 สิงหาคม 2568 
จนถึง 21 กันยายน 2568

***

*Objectives: ฟังก์ชันการทํางานของระบบที่ประสงค์ให้มีในระบบแยกตามกลุ่มผู้ใช้*
1. เจ้าของร้าน/ผู้จัดการ
- ดูรายงานยอดขาย, รายรับต่อวัน/เดือน
- จัดการสมาชิก (แต้ม, ส่วนลด, โปรโมชั่น)

2. พนักงาน
- รับออเดอร์และคิดเงินผ่านระบบ POS
- ตรวจสอบสถานะการจองคิวแบบเรียลไทม์
- อัปเดตสต็อกสินค้า

3. ลูกค้า
- จองคิวออนไลน์ (เลือกวันที่, เวลา, จำนวนคน)
- สมัครสมาชิก / ล็อกอิน
- ตรวจสอบแต้มสะสม และรับสิทธิพิเศษ

***

_*Initial Architecture Diagram:*_
<img alt="image" src="https://github.com/Bank-e/Cloud_Project/blob/main/Wiki%20resource/Architecture%20Diagram%20V.2.jpg?raw=true" />

***

_*ภาพแสดงความคืบหน้าในการทํางานจาก Github Repo Project*_
<img alt="image" src="https://github.com/Bank-e/Cloud_Project/blob/main/Wiki%20resource/progress%201.1.jpg?raw=true" />
<img alt="image" src="https://github.com/Bank-e/Cloud_Project/blob/main/Wiki%20resource/progress%201.3.jpg?raw=true" />

**การจำแนกประเภทของแต่ละ task**
- 🟪 UI
- 🟦 Frontend
- 🟧 Backend
- 🌸 Database

**ซึ่ง Task ทั้งหมดมี 44 tasks ที่ต้องทำ**

> **สำเร็จแล้ว**: 20 tasks (คิดเป็น 45% ในขณะนี้)

> **ต้องทำอีก**: 24 tasks

***

### _*S – Situation (สถานการณ์)*_

โปรเจกต์ต้องพัฒนา 3 ระบบหลัก:

- Reservation System (จองคิวลูกค้า)
- POS System (Point of Sale)
- Membership System (สมาชิก)

**Pain Points**
- ไม่มี UI ที่ชัดเจน → ทีม Frontend เริ่มพัฒนาไม่ได้
- ยังไม่ได้ออกแบบฐานข้อมูล → ทีม Backend ไม่รู้โครงสร้างสำหรับ DynamoDB


***


### _*T – Task (เป้าหมาย)*_

- *UI*: ส่งมอบ Mockup ครบทุกหน้าสำหรับทั้ง 3 ระบบ พร้อม Design System

- *Database*: ออกแบบ DynamoDB Table สำหรับ 3 ระบบ ให้เหมาะกับ Query Pattern

- *Integration Ready*: ให้ข้อมูล UI + Database พร้อมสำหรับการต่อยอด Backend

**KPI**

- UI เสร็จ ≥ 100% ของ Scope (13 หน้า)

- DynamoDB Table Design ครบทั้ง 3 ระบบ พร้อม Key/Attribute

- มี Data Model + ER-like Diagram (แม้ DynamoDB ไม่มี Relational แต่ต้องอธิบาย PK/SK)


***


### _*A – Action (การลงมือทำ)*_

 **1. ออกแบบ UI**
- ใช้ Figma ออกแบบ Wireframe → High-Fidelity Mockup
- จัดทำ Design System (Color Palette, Font, Components)
- ทำ Responsive Design รองรับ Desktop/Mobile
- สร้าง Components Reusable: Button, Form, Modal, Navbar

 **2. ออกแบบฐานข้อมูล (DynamoDB)**

ออกแบบ Table สำหรับแต่ละระบบ (Key Design เพื่อรองรับ Query ได้เร็ว):


_(a) Reservation System_

> **Table**: Reservations

> **Partition Key**: ReservationID (UUID)

> **Attributes**: CustomerID, DateTime, ServiceType, Status

> **GSIs**: CustomerID-DateTime สำหรับค้นหาการจองตามลูกค้า


_(b) POS System_

> **Table**: Sales

> **Partition Key**: SaleID

> **Attributes**: ProductID, Quantity, Price, DateTime, PaymentMethod

> **GSI**: DateTime เพื่อรายงานยอดขายตามช่วงเวลา


_(c) Membership System_

> **Table**: Members

> **Partition Key**: MemberID

> **Attributes**: Name, Email, Phone, Points

> **GSI**: Email สำหรับค้นหาสมาชิกด้วยอีเมล


 **3. เชื่อมโยง UI & Database**

ระบุในเอกสารว่า แต่ละหน้า UI จะดึง/บันทึกข้อมูลใด เช่น

- _หน้า Reservation Form_ → เขียนข้อมูลไป Reservations

- _หน้า POS Checkout_ → บันทึกลง Sales

- _หน้า Member Profile_ → Update Members

 **4. การทดสอบเบื้องต้น**

- Mock Data ด้วย AWS DynamoDB Local เพื่อตรวจสอบ Query

- ตรวจสอบการ Mapping ระหว่าง Field ใน UI กับ Attribute ใน Table


***


### _*R – Result (ผลลัพธ์)*_

- UI เสร็จ 100% (13 หน้า ครบทุกระบบ)
- ออกแบบ DynamoDB Table 3 ชุด ครบทั้ง Attribute, Key, และ GSI
- จัดทำ Data Model Document (แสดง Table, Attribute, Query Pattern)
- สร้าง Figma Spec + JSON Schema สำหรับการพัฒนา Backend


***

