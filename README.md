# Buffet Restaurant Management System API

Backend (REST API + SignalR) สำหรับระบบจัดการร้านบุฟเฟต์ ครอบคลุมตั้งแต่การสมัครสมาชิก จองโต๊ะ เช็คอิน สั่งอาหาร คิว/เสิร์ฟ คิดเงิน ชำระเงินผ่าน QR (PromptPay) พิมพ์ใบเสร็จและบิลครัว รวมถึงระบบจัดการพนักงาน ลงเวลาทำงาน และแดชบอร์ดยอดขาย

> Frontend ของโปรเจกต์นี้เป็น **Angular** (deploy ที่ `buffet-restaurant-management-system.vercel.app`) — โปรเจกต์นี้คือฝั่ง Backend เท่านั้น

---

## สารบัญ

- [ภาพรวมระบบ](#ภาพรวมระบบ)
- [เทคโนโลยีที่ใช้](#เทคโนโลยีที่ใช้)
- [โครงสร้างโปรเจกต์](#โครงสร้างโปรเจกต์)
- [การตั้งค่า (Configuration)](#การตั้งค่า-configuration)
- [วิธีรัน (Getting Started)](#วิธีรัน-getting-started)
- [การเชื่อมต่อ Frontend](#การเชื่อมต่อ-frontend)
- [โครงสร้างฐานข้อมูล](#โครงสร้างฐานข้อมูล)
- [API Reference](#api-reference)
- [SignalR](#signalr)
- [การพิมพ์ใบเสร็จ / บิลครัว](#การพิมพ์ใบเสร็จ--บิลครัว)
- [การชำระเงินผ่าน PromptPay](#การชำระเงินผ่าน-promptpay)
- [ระบบลงเวลาทำงาน](#ระบบลงเวลาทำงาน)
- [Docker / Deploy](#docker--deploy)
- [ข้อควรระวัง](#ข้อควรระวัง)

---

## ภาพรวมระบบ

ระบบบุฟเฟต์ 1 สาขา ครอบคลุมวงจรการให้บริการตั้งแต่ต้นจนจบ:

```
ลูกค้าจองโต๊ะ ──► QR เช็คอิน ──► เช็คอินที่ร้าน ──► สั่งอาหาร (หน้าร้าน/ล่วงหน้า)
                                                          │
                        ครัวรับออเดอร์ ◄───────────────────┘
                              │
                              ▼
                    เสิร์ฟ ──► คิดเงิน ──► ชำระเงิน (เงินสด/โอน QR) ──► พิมพ์ใบเสร็จ
```

### โมดูลหลัก

| โมดูล | คำอธิบาย |
|---|---|
| **Authentication** | JWT Bearer — สมาชิกกับพนักงานแยก token กัน (อายุ 1 ชม. / 8 ชม.) |
| **Booking** | จองโต๊ะ, คิว, มัดจำ 50%, QR เช็คอิน, เช็คอิน, ยกเลิกอัตโนมัติเมื่อเกินเวลา |
| **Cart / Order** | ตะกร้าสินค้า (แยกตามโต๊ะ/การจอง), checkout แยก "สั่งหน้าร้าน" กับ "สั่งล่วงหน้า" |
| **Kitchen** | หน้าจอครัว, บิลครัวพร้อม QR เสิร์ฟ, เปลี่ยนสถานะออเดอร์ |
| **Bill / Payment** | เปิดบิล (Walk-in / จากการจอง), ปิดบิล, ค่าปรับ, ส่วนลด, ชำระเงินผ่าน PromptPay |
| **Manager** | อนุมัติพนักงาน, จัดการโต๊ะ, เปลี่ยนโต๊ะ, แก้ข้อมูลพนักงาน/ค่าจ้าง |
| **Menu / Discount / ResConfig** | จัดการเมนู (อัปโหลดรูป Cloudinary), ส่วนลด, ราคาผู้ใหญ่/เด็ก/ค่าปรับ |
| **Dashboard** | ยอดขายวันนี้, ลูกค้าวันนี้, ช่วงเวลาที่คึกคัก, กราฟรายวัน/เดือน/ปี, สรุปแคชเชียร์ |
| **Attendance** | ลงเวลาเข้า-ออกงานด้วย GPS (ต้องอยู่ในรัศมี 1 กม.), คำนวณรายได้ตามชั่วโมง |

---

## เทคโนโลยีที่ใช้

| ชั้น | แพ็กเกจ | เวอร์ชัน | หน้าที่ |
|---|---|---|---|
| Runtime | .NET | `net9.0` | Target framework |
| Web | ASP.NET Core Web API | 9.x | REST + SignalR |
| ORM | `Pomelo.EntityFrameworkCore.MySql` | `9.0.0` | EF Core provider สำหรับ MySQL |
| DB Driver | `MySqlConnector` | `2.6.1` | MySqlConnector สำหรับ `ServerVersion.AutoDetect` |
| Micro-ORM | `Dapper` | `2.1.79` | Raw SQL สำหรับสถิติแดชบอร์ด |
| Auth | `Microsoft.AspNetCore.Authentication.JwtBearer` | `9.0.0` | ตรวจสอบ JWT |
| JWT | `System.IdentityModel.Tokens.Jwt` / `Microsoft.IdentityModel.Tokens` | `8.15.0` | ออกและ validate token |
| Password | `BCrypt.Net-Next` | `4.0.3` | เข้ารหัสรหัสผ่าน |
| Image | `CloudinaryDotNet` | `1.27.8` | อัปโหลดรูปโปรไฟล์/เมนู/QR |
| QR | `QRCoder` | `1.7.0` | สร้าง QR Code |
| Printing | `SkiaSharp` | `4.151.0` | วาดใบเสร็จ/บิลครัวเป็น bitmap |
| ESC/POS | `ESCPOS_NET` | `3.0.0` | คำสั่งเครื่องพิมพ์ (มีโค้ดตัวอย่างใน `TestDbControllers.cs`) |
| Email | `MailKit` | `4.16.0` | ส่ง OTP ผ่าน Gmail SMTP |
| Env | `dotenv.net` | `4.0.0` | โหลดค่าจากไฟล์ `.env` |
| Swagger | `Swashbuckle.AspNetCore` | `7.2.0` | เอกสาร OpenAPI |
| JSON | `System.Text.Json` | `11.0.0-rc.3` | (prerelease) |
| Image Processing | `SixLabors.ImageSharp` | `2.1.8` | ประมวลผลภาพ |

> ⚠️ `System.Text.Json` และ `System.Security.Cryptography.Pkcs` เป็นเวอร์ชัน **rc (release candidate)** ที่ประกาศว่าไม่รองรับ `net9.0` — `dotnet build` จึงขึ้น warning 27 รายการ (ไม่มี error)

---

## โครงสร้างโปรเจกต์

```
Buffet_Restaurant_Managment_System_API/
├── Program.cs                          # Startup: DI, JWT, CORS, SignalR, Swagger, Cloudinary, DB
├── Controllers/                        # 16 controller
│   ├── AuthController.cs               # สมัคร/เข้าสู่ระบบ, OTP, รีเซ็ตรหัสผ่าน
│   ├── BookingController.cs            # จองโต๊ะ, เช็คอิน, QR เช็คอิน
│   ├── CartController.cs               # ตะกร้าสินค้า
│   ├── OrderController.cs              # checkout, บิลครัว, สถานะออเดอร์, พิมพ์
│   ├── BillController.cs               # เปิด/ปิดบิล, ค่าปรับ, ใบเสร็จ
│   ├── PaymentController.cs            # PromptPay QR + ยืนยันการชำระเงิน
│   ├── DashboardController.cs          # สถิติยอดขาย (Dapper raw SQL)
│   ├── ManagerController.cs            # อนุมัติพนักงาน, จัดการโต๊ะ, แก้ข้อมูลพนักงาน
│   ├── MenuController.cs               # CRUD เมนู + อัปโหลดรูป
│   ├── DiscountController.cs           # CRUD ส่วนลด
│   ├── ResconfigController.cs          # ตั้งค่าราคา/ชื่อร้าน
│   ├── ResImageController.cs           # จัดการรูปภาพร้าน
│   ├── AttendanceController.cs         # ลงเวลาเข้า-ออก, คำนวณรายได้
│   ├── PrintController.cs              # พิมพ์ใบเสร็จ (ESC/POS)
│   ├── ManagerLocationController.cs    # ตั้งพิกัดร้าน (สำหรับเช็ค GPS)
│   └── TestDbControllers.cs            # เช็คการเชื่อมต่อ DB / ทดสอบพิมพ์
├── Data/
│   └── restaurantDbContext.cs          # EF Core DbContext (16 DbSet)
├── Models/                             # 17 ไฟล์ — Entity ของแต่ละตาราง
├── Dtos/                               # 25 ไฟล์ — Request/Response DTO
├── Services/
│   ├── PromptPayService.cs             # เรียก InwCloud PromptPay API
│   ├── ShopLocationService.cs          # อ่าน/เขียน shop_location.json
│   ├── GeoHelper.cs                    # คำนวณระยะทาง Haversine
│   └── AttendanceLogService.cs         # (legacy) บันทึกลงเวลาเป็นไฟล์ JSON
├── Hubs/
│   └── tableStatusHub.cs               # SignalR hub
├── Properties/launchSettings.json
├── appsettings.json / appsettings.Development.json
├── Dockerfile
└── .env                                # ไฟล์ secret (อยู่ใน .gitignore)
```

### ความสัมพันธ์ของข้อมูล

```
Member ──< Booking ──< GroupTables >── Tables
                  │
                  └──< Bill ──< Orders ──< Order_detail >── Menu
                        │  │
                        │  └──< Payment
                        └──< Cart ──< Cart_item >── Menu

Employee ──< TimeLog
Employee ──< Bill
Discount ──< Bill
Resconfig ──< Bill
```

---

## การตั้งค่า (Configuration)

### 1. Environment Variables — ไฟล์ `.env`

สร้างไฟล์ `.env` ที่ root โปรเจกต์ (ไฟล์นี้อยู่ใน `.gitignore` แล้ว) — `Program.cs` เรียก `DotEnv.Load()` เพื่ออ่านค่าเหล่านี้:

```bash
# ── ฐานข้อมูล MySQL ──
DB_HOST=your-mysql-host
DB_PORT=3306
DB_USERNAME=your-username
DB_PASSWORD=your-password
DB_DATABASE=your-database

# ── Cloudinary (อัปโหลดรูปโปรไฟล์พนักงาน / เมนู / QR Code) ──
CLOUDINARY_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret

# ── PromptPay (ผ่าน InwCloud gateway) ──
API_KEY_PAYMENT=your-promptpay-api-key
```

ค่าทั้ง 5 ตัวแรกถูกแทนที่เข้าไปใน connection string ของ `appsettings.json`:

```json
"DefaultConnection": "Server={DB_HOST};Port={DB_PORT};Database={DB_DATABASE};User={DB_USERNAME};Password={DB_PASSWORD};SslMode=VerifyFull;Convert Zero Datetime=True"
```

### 2. `appsettings.json`

```json
{
  "Jwt": {
    "Key": "<JWT signing key — ควรย้ายไปเก็บใน .env>",
    "Issuer": "MyCompanyApi",
    "Audience": "BuffetRestaurantApp"
  },
  "ConnectionStrings": { "DefaultConnection": "..." },
  "Logging": { "LogLevel": { "Default": "Information", "Microsoft.AspNetCore": "Warning" } },
  "AllowedHosts": "*"
}
```

### 3. ค่าที่อ่านจาก `IConfiguration` (มีค่า default ในโค้ด)

| คีย์ | ค่า default | ใช้ทำอะไร |
|---|---|---|
| `FrontendBaseUrl` | `https://buffet-restaurant-management-system.vercel.app` | สร้าง URL ฝังใน QR Code (เช็คอิน / เสิร์ฟ) |
| `Jwt:Key` | `DefaultFallbackSecretKey1234567890` | ถ้าไม่ได้ตั้งค่า (ค่า fallback นี้ควรเปลี่ยน) |

### 4. ค่าใน `.env` ที่ถูกอ่านโดยตรง

| คีย์ | จุดที่อ่าน |
|---|---|
| `CLOUDINARY_NAME` / `CLOUDINARY_API_KEY` / `CLOUDINARY_API_SECRET` | `Program.cs` — สร้าง `Cloudinary` singleton |
| `API_KEY_PAYMENT` | `PromptPayService` — Bearer token สำหรับเรียก InwCloud |
| `DB_*` | `Program.cs` — ประกอบ connection string |

---

## วิธีรัน (Getting Started)

### ความต้องการระบบ

- [.NET SDK 9.0](https://dotnet.microsoft.com/download/dotnet/9.0)
- MySQL 8.x (หรือ MariaDB) พร้อมฐานข้อมูลที่สร้างไว้แล้ว
- (ทางเลือก) เครื่องพิมพ์ thermal 80mm ที่เปิดพอร์ต **9100** หรือโปรแกรมจำลองอย่าง **Hercules**

### ขั้นตอน

```bash
# 1. ติดตั้งแพ็กเกจทั้งหมด
dotnet restore

# 2. สร้างไฟล์ .env (ดูหัวข้อ "การตั้งค่า" ข้างบน)
#    DB_HOST, DB_PORT, DB_USERNAME, DB_PASSWORD, DB_DATABASE
#    CLOUDINARY_NAME, CLOUDINARY_API_KEY, CLOUDINARY_API_SECRET
#    API_KEY_PAYMENT

# 3. สร้าง schema ตารางในฐานข้อมูล MySQL

# 4. รัน
dotnet run
```

### URL ที่ใช้งานได้

| URL | รายละเอียด |
|---|---|
| `http://localhost:5277` | API (base URL) |
| `http://localhost:5277/swagger` | Swagger UI — เอกสารและทดสอบ API แบบ interactive |

### ⚠️ เรื่องสำคัญเรื่อง Port

`Program.cs` บรรทัดที่ 15 เรียก:

```csharp
builder.WebHost.UseUrls("http://0.0.0.0:5277", "http://[::]:5277");
```

ค่านี้มี **precedence สูงกว่า** ตัวแปร `ASPNETCORE_URLS` — ผมทดสอบจริงแล้ว โดยตั้ง `ASPNETCORE_URLS=http://localhost:9999` และรันด้วย `--no-launch-profile` แอปยังคงฟังที่ **5277** เท่านั้น

**ผลกระทบ:** `Dockerfile` ตั้ง `ENV ASPNETCORE_URLS=http://+:8080` และ `EXPOSE 8080` แต่ค่านี้จะถูก override จาก `UseUrls` — ถ้าจะ deploy บน Railway ต้องแก้ `Program.cs` ให้อ่านจาก `ASPNETCORE_URLS`/`PORT` แทนการ hardcode (ดูหัวข้อ [Docker / Deploy](#docker--deploy))

### การทดสอบการเชื่อมต่อฐานข้อมูล

```bash
curl http://localhost:5277/api/Test/check-db
```

ถ้าคืน `{"Message":"เชื่อมต่อสำเร็จ!"}` แปลว่าเชื่อมต่อ MySQL ได้แล้ว

---

## การเชื่อมต่อ Frontend

### CORS

`Program.cs` ลงทะเบียน policy ชื่อ `AllowAngular` ซึ่งอนุญาต origin:

- `http://localhost:4200` (Angular dev server)
- `https://buffet-restaurant-management-system.vercel.app` (production)

พร้อม `AllowAnyMethod()`, `AllowAnyHeader()`, `AllowCredentials()` และ expose header `ngrok-skip-browser-warning` (รองรับการทดสอบผ่าน ngrok)

### การยืนยันตัวตน

ทุก response ของ `login-employee` และ `login-member` จะคืน JWT กลับมาใน field `Token` ให้ส่งต่อเป็น header:

```
Authorization: Bearer <token>
```

**สิทธิ์ตาม role** — role มาจาก claim `role` ซึ่งเซ็ตเป็นค่า `Department` ของพนักงาน (ค่า default `"พนักงาน"`) ส่วนสมาชิกจะได้ role เป็น `"Member"`

| Role | หมายถึง |
|---|---|
| `Member` | สมาชิก / ลูกค้า |
| `เจ้าของร้าน` | เจ้าของร้าน — เข้าถึง endpoint ที่มี `[Authorize(Roles = "เจ้าของร้าน")]` |
| *(ค่าอื่น ๆ ของ Department)* | พนักงานแต่ละแผนก เช่น `แคชเชียร์` |

> ⚠️ Endpoint ที่มี `[Authorize(Roles = "เจ้าของร้าน")]` จะคืน `401` ถ้าไม่ได้ส่ง token ที่มี role ตรงกัน — ส่วน endpoint อื่น **เปิดให้เรียกได้โดยไม่ต้องยืนยันตัวตน**

---

## โครงสร้างฐานข้อมูล

16 ตารางใน MySQL (ชื่อตารางตามที่ map ใน `restaurantDbContext.cs`):

| ตาราง | คำอธิบาย | คีย์หลัก |
|---|---|---|
| `member` | สมาชิก / ลูกค้า | `Member_id` |
| `employee` | พนักงาน | `Emp_id` |
| `Booking` | การจองโต๊ะ | `Booking_id` |
| `GroupTables` | ตารางเชื่อมโต๊ะ ↔ การจอง ↔ บิล | `GroupTable_id` |
| `Tables` | โต๊ะในร้าน | `Table_id` |
| `Bill` | บิล (เชื่อมกับ `Booking` แบบ optional) | `Bill_id` |
| `Orders` | ออเดอร์ (หน้าร้าน / ล่วงหน้า) | `Order_id` |
| `Order_detail` | รายการอาหารในออเดอร์ + ราคาตอนสั่ง | `Orderdetail_id` |
| `Menu` | เมนูอาหาร | `Menu_id` |
| `Cart` | ตะกร้าสินค้า (ผูก `Table_id` หรือ `Booking_id`) | `Cart_id` |
| `Cart_item` | รายการในตะกร้า | `Cartitem_id` |
| `Payment` | ประวัติการชำระเงิน | `Payment_ID` |
| `Discount` | ส่วนลด | `Discount_id` |
| `Res_Config` | ตั้งค่าร้าน (ราคาผู้ใหญ่/เด็ก/ค่าปรับ) | `Config_id` |
| `Res_Image` | รูปภาพของร้าน | `Image_id` |
| `TimeLog` | บันทึกเวลาเข้า-ออกงาน | `Timelog_id` |

### ค่าคงที่ / คำศัพท์สำคัญที่ใช้ในระบบ

| ค่า | ที่ใช้ | ความหมาย |
|---|---|---|
| `ว่าง` | `Tables.Table_Status` | โต๊ะว่างพร้อมให้จองหรือเปิดบิล |
| `ติดจอง` | `Tables.Table_Status` | โต๊ะถูกจองไว้ แต่ยังไม่เช็คอิน |
| `ไม่ว่าง` | `Tables.Table_Status` | โต๊ะกำลังใช้งาน |
| `Pending` | `Booking.Booking_Status` | รอเจ้าของร้านยืนยัน |
| `Confirmed` | `Booking.Booking_Status` | ยืนยันแล้ว (โต๊ะถูกล็อกเป็น `ติดจอง` + ออก QR เช็คอิน) |
| `Cancelled` | `Booking.Booking_Status` | ยกเลิก (โต๊ะคืนเป็น `ว่าง`) |
| `Arrived` | `Booking.Booking_Status` | สร้างบิลจากใบจองแล้ว |
| `Completed` | `Booking.Booking_Status` | เช็คอินเรียบร้อย |
| `รับออเดอร์` | `Orders.Order_Status` | รับออเดอร์ล่วงหน้าแล้ว รอลูกค้ามาเช็คอิน |
| `กำลังจัดเตรียมอาหาร` | `Orders.Order_Status` | เข้าครัวแล้ว |
| `กำลังนำเสิร์ฟ` | `Orders.Order_Status` | กำลังนำเสิร์ฟ |
| `เสร็จสิ้น` | `Orders.Order_Status` | เสร็จแล้ว (นับรายการที่ต้องจ่ายเพิ่ม) |
| `สั่งหน้าร้าน` / `สั่งล่วงหน้า` | `Orders.Order_type` | ประเภทการสั่ง |
| `ทำงานปัจจุบัน` | `Employee.Employee_Status` | พนักงานที่อนุมัติแล้ว (สามารถ login ได้) |
| `ลาออก` | `Employee.Employee_Status` | ลาออกแล้ว |
| *(null หรือ `""`)* | `Employee.Employee_Status` | รอการอนุมัติจากเจ้าของร้าน |
| `เงินสด` / `โอน` | `Bill.PaymentMethod`, `Payment.PaymentMethod` | วิธีชำระเงิน |
| `1` | `Payment.Payment_Type` | หน้าร้าน |

---

## API Reference

ทุก endpoint อยู่ภายใต้ prefix `/api/{ชื่อController}`

### 🔐 Auth — `/api/Auth`

| Method | Path | รายละเอียด |
|---|---|---|
| `POST` | `login-employee` | เข้าสู่ระบบพนักงาน (`multipart/form-data`: `Phone`, `Password`) → JWT อายุ 8 ชม. ต้องมีสถานะ `ทำงานปัจจุบัน` |
| `POST` | `login-member` | เข้าสู่ระบบสมาชิก (`multipart/form-data`: `Phone`, `Password`) → JWT อายุ 1 ชม. |
| `POST` | `register-employee` | สมัครพนักงาน (`multipart/form-data`) พร้อมอัปโหลดรูปโปรไฟล์ → สถานะเริ่มต้นรออนุมัติ |
| `POST` | `register-member` | สมัครสมาชิก (`application/json`: `Fullname`, `Email`, `Phone`, `Password`, `Birthday`) |
| `PUT` | `HashPassword?id=` | เข้ารหัสรหัสผ่านที่ยังเป็น plaintext ให้เป็น BCrypt (ใช้ครั้งเดียวในการ migrate) |
| `POST` | `send-otp?email=` | ส่ง OTP 6 หลักทางอีเมล (เก็บใน cache 5 นาที) |
| `POST` | `verify-otp` | ตรวจสอบ OTP → ตั้ง flag `Verified_{email}` ไว้ 10 นาที |
| `POST` | `reset-password` | ตั้งรหัสผ่านใหม่ (ต้องผ่านการ verify OTP ก่อน) |
| `PUT` | `edit-profile-employee` | แก้ไขโปรไฟล์พนักงาน (`multipart/form-data`) — เปลี่ยนชื่อ/เบอร์/อีเมล/รหัสผ่าน/รูป |

### 📅 Booking — `/api/Booking`

| Method | Path | รายละเอียด |
|---|---|---|
| `GET` | `available-tables` | รายการโต๊ะทั้งหมด (พร้อมเรียกยกเลิกการจองที่หมดเวลา) |
| `GET` | `member/{memberId}` | ประวัติการจองของสมาชิก |
| `GET` | `{id}` | รายละเอียดการจอง |
| `GET` | `checkin-info?bookingId=&tableId=` | ข้อมูลสำหรับหน้าเช็คอิน |
| `POST` | `create` | สร้างการจอง (`Member_id`, `Booking_DateTime`, `Adult_Count`, `Child_Count`, `Table_ids`) — คำนวณยอดมัดจำ 50% จากราคาใน `Resconfig` |
| `POST` | `checkin` | เช็คอิน: เปลี่ยนโต๊ะเป็น `ไม่ว่าง`, สร้าง/ผูกบิล, ดันออเดอร์ล่วงหน้าเข้าครัว, พิมพ์บิลครัว |
| `PATCH` | `{id}/status` | เปลี่ยนสถานะการจอง — `Confirmed` จะล็อกโต๊ะ + ออก QR เช็คอิน (อัปโหลด Cloudinary) |
| `PUT` | `update/{id}` | แก้ไขเวลา/จำนวนคน (เช็ค conflict เรื่องเวลาที่ซ้ำ) |
| `DELETE` | `{id}` | ยกเลิกการจอง (เทียบเท่ากับเปลี่ยนสถานะเป็น `Cancelled`) |

> ⏱️ การจองสถานะ `Confirmed` จะถูกยกเลิกอัตโนมัติถ้าเลยเวลานัดไป 30 นาที (grace period) — ตรวจสอบทุกครั้งที่เรียก endpoint ของ Booking

### 🛒 Cart — `/api/Cart`

| Method | Path | รายละเอียด |
|---|---|---|
| `POST` | `add-item` | เพิ่ม/ลด/ลบสินค้าในตะกร้า (`TableId` **หรือ** `BookingId`, `MenuId`, `Quantity`) — ส่ง `Quantity` เป็น 0 เพื่อลบรายการ |
| `DELETE` | `delete-item/{cartItemId}` | ลบรายการออกจากตะกร้า |
| `GET` | `get-items/{tableId}` | ดึงตะกร้าของโต๊ะ (สั่งหน้าร้าน) |
| `GET` | `get-items-by-booking/{bookingId}` | ดึงตะกร้าของการจอง (สั่งล่วงหน้า) |

### 🍳 Order — `/api/Order`

| Method | Path | รายละเอียด |
|---|---|---|
| `POST` | `checkout` | สั่งอาหาร (`CartId`, `BillId`/`BookingId`, `OrderType`) — `OrderType` = `preorder` หรือ `สั่งล่วงหน้า` จะเข้าสถานะ `รับออเดอร์` รอเช็คอิน, ส่วน `สั่งหน้าร้าน` เข้าครัวทันที + พิมพ์บิลครัว |
| `GET` | `getKitchenTicket/{orderId}?print=` | สลิปบิลครัว + QR เสิร์ฟ (ใส่ `?print=true` เพื่อสั่งพิมพ์ซ้ำ) |
| `GET` | `getKitchenActiveOrders` | ออเดอร์ที่กำลังทำ + จำนวนที่เสร็จวันนี้ |
| `GET` `POST` | `{orderId}/serve` | ทำเสร็จแล้ว (สถานะ → `เสร็จสิ้น`) |
| `GET` `POST` | `getServeInfo/{orderId}` | ข้อมูลเสิร์ฟ (สถานะ → `กำลังนำเสิร์ฟ`) |
| `GET` | `getOrderDetails/{orderId}` | รายการสินค้าในออเดอร์ |
| `GET` | `getOrderStatus/{orderId}` | สถานะออเดอร์ + รายการ (สำหรับหน้า Track Order ของลูกค้า) |
| `GET` | `getBillPricedItems/{billId}` | รายการที่**ต้องจ่ายเพิ่ม** (เฉพาะรายการ `PriceAtOrderTime > 0` และออเดอร์สถานะ `เสร็จสิ้น`) |
| `GET` | `getActiveOrdersByBill/{id}` | ประวัติออเดอร์ทั้งหมดของบิล |

### 🧾 Bill — `/api/Bill`

| Method | Path | รายละเอียด |
|---|---|---|
| `POST` | `walk-in` | เปิดบิลลูกค้า walk-in (`Config_id`, `Table_ids`, `Emp_id`, `NumAdults`, `NumChildren`, `Discount_id`) — โต๊ะถูกล็อกเป็น `ไม่ว่าง` |
| `POST` | `CreateBillFromBooking/{bookingId}` | สร้างบิลจากใบจอง + ผูก `Bill_id` เข้า `GroupTables` (สถานะการจอง → `Arrived`) |
| `PUT` | `close/{billId}` | ปิดบิล — บันทึกลง `Payment`, ลบออเดอร์ที่ยังไม่เสร็จ, คืนโต๊ะเป็น `ว่าง` |
| `GET` | `getBill` | บิลที่ยังเปิดอยู่ (`Closed_at == null`) |
| `GET` | `getReceipt` | ใบเสร็จที่ปิดแล้ว |
| `GET` | `getBillById/{billId}` | รายละเอียดบิล |
| `GET` | `active-by-table/{tableId}` | บิลที่กำลังเปิดอยู่ของโต๊ะนั้น |
| `PUT` | `update/{billId}` | แก้ไขบิล (ค่าปรับ, จำนวนผู้ใหญ่/เด็ก, ส่วนลด) |
| `PUT` | `updateFine/{billId}` | แก้ไขเฉพาะค่าปรับ |
| `DELETE` | `delete/{billId}` | ลบบิล + คืนสถานะโต๊ะ |

### 💳 Payment — `/api/Payment`

| Method | Path | รายละเอียด |
|---|---|---|
| `POST` | `generate-qr` | สร้าง QR ชำระ**ค่ามัดจำ** (`BookingId`) → คืน `qr_data`, `transaction_id` |
| `POST` | `check-status` | เช็คสถานะ transaction (body เป็น JSON string ของ transactionId) |
| `POST` | `generate-checkout-qr` | สร้าง QR ชำระ**ตอนเช็คเอาท์** (`BillId`, `TotalAmount`) — หักค่ามัดจำออกก่อน |
| `POST` | `verify-payment` | ยืนยันการโอน → บันทึก `Payment`, ปิดบิล, คืนโต๊ะ (`BillId`, `TransactionId`) |
| `PUT` | `update-payment-method/{billId}` | แก้วิธีชำระเงินของบิล/ใบเสร็จ |

### 👔 Manager — `/api/Manager`

| Method | Path | รายละเอียด | สิทธิ์ |
|---|---|---|---|
| `GET` | `getEmployeesNotApproved` | พนักงานที่รออนุมัติ | 🔒 เจ้าของร้าน |
| `POST` | `approveEmployee?empId=` | อนุมัติพนักงาน + ตั้งวันที่เริ่มงาน | 🔒 เจ้าของร้าน |
| `POST` | `rejectEmployee?empId=` | ปฏิเสธพนักงาน (ลบออกจากระบบ) | 🔒 เจ้าของร้าน |
| `GET` | `getAllEmployees` | พนักงานที่ทำงานอยู่ + ที่ลาออก | 🔒 เจ้าของร้าน |
| `GET` | `getEmployeeById?empId=` | ข้อมูลพนักงานรายคน | — |
| `POST` | `AddTable` | เพิ่มโต๊ะ + สร้าง QR Code สั่งอาหาร (อัปโหลด Cloudinary) | 🔒 เจ้าของร้าน |
| `GET` | `getTables` | โต๊ะทั้งหมด | — |
| `GET` | `getTableById?tableId=` | โต๊ะรายตัว | — |
| `GET` | `getTableId?tableName=` | หา `Table_id` จากเลขโต๊ะ | — |
| `DELETE` | `deleteTable?tableId=` | ลบโต๊ะ | 🔒 เจ้าของร้าน |
| `PUT` | `updateTables` | เปลี่ยนเลขโต๊ะ | — |
| `PUT` | `updateTablestatus` | เปลี่ยนสถานะโต๊ะ (แจ้ง SignalR ด้วย) | — |
| `GET` | `by-bill/{billId}` | โต๊ะที่ผูกกับบิล | — |
| `PUT` | `change-table/{billId}` | เปลี่ยนโต๊ะของบิล (คืนโต๊ะเดิม + ล็อกโต๊ะใหม่) | — |
| `PUT` | `updateDepartmentEmp` | เปลี่ยนแผนก (= role ของ JWT) | — |
| `PUT` | `updateStatusEmp` | เปลี่ยนสถานะพนักงาน | — |
| `PUT` | `updateTypeEmp` | เปลี่ยนประเภทพนักงาน | — |
| `PUT` | `updateWageStartTimeEndTimeEmp` | ตั้งค่าจ้าง + เวลาเริ่ม/สิ้นสุด | — |

### 📊 Dashboard — `/api/Dashboard`

| Method | Path | รายละเอียด |
|---|---|---|
| `GET` | `overview` | ยอดขายวันนี้, จำนวนลูกค้าวันนี้, ช่วงเวลาที่คึกคักที่สุด |
| `GET` | `sales-chart?type=&selectedDate=` | กราฟยอดขาย — `type` = `daily` (7 วันล่าสุด), `monthly` (12 เดือน), `yearly` (5 ปี) |
| `GET` | `cashier-stats?type=` | สรุปแคชเชียร์: ยอดรับสุทธิ, เงินสด, โอน, ผู้ใหญ่/เด็ก, ค่าปรับ, ส่วนลด |
| `GET` | `hourly-chart?selectedDate=` | ยอดขาย/จำนวนคนรายชั่วโมง |

### ⏰ Attendance — `/api/Attendance`

| Method | Path | รายละเอียด |
|---|---|---|
| `POST` | `clock-in` | ลงเวลาเข้า (`EmployeeId`, `Latitude`, `Longitude`) — ต้องอยู่ในรัศมี 1 กม. จากร้าน |
| `POST` | `clock-out` | ลงเวลาออก + แจ้งเตือนถ้าทำงานน้อยกว่า 13 ชม. |
| `GET` | `logs` | ประวัติการลงเวลาทั้งหมด |
| `GET` | `income/{empId}` | รายได้รายวัน/เดือน/รวม (คิดตามชั่วโมงจริง) |

### 🍽️ Menu / Discount / ResConfig / ResImage

| Method | Path | รายละเอียด | สิทธิ์ |
|---|---|---|---|
| `GET` | `/api/Menu` | เมนูทั้งหมด | — |
| `GET` | `/api/Menu/{id}` | เมนูรายการ | — |
| `POST` | `/api/Menu` | เพิ่มเมนู (`multipart/form-data`) + อัปโหลดรูป | — |
| `PUT` | `/api/Menu/{id}` | แก้ไขเมนู | — |
| `GET` | `/api/Discount` | ส่วนลดทั้งหมด | — |
| `GET` | `/api/Discount/{id}` | ส่วนลดรายการ | — |
| `POST` | `/api/Discount/add` | เพิ่มส่วนลด | 🔒 เจ้าของร้าน |
| `PUT` | `/api/Discount/update/{id}` | แก้ไขส่วนลด | 🔒 เจ้าของร้าน |
| `DELETE` | `/api/Discount/{id}` | ลบส่วนลด | 🔒 เจ้าของร้าน |
| `GET` | `/api/ResConfig` | ค่าตั้งค่าร้านทั้งหมด | — |
| `POST` | `/api/ResConfig/add-config` | เพิ่มค่าตั้งค่าร้าน | — |
| `PUT` | `/api/ResConfig/updateConfig` | แก้ไขชื่อร้าน/โทร/ราคาผู้ใหญ่-เด็ก/ค่าปรับ | 🔒 เจ้าของร้าน |
| `GET` | `/api/ResImage` | รูปภาพร้านทั้งหมด | — |
| `POST` | `/api/ResImage/upload` | อัปโหลดรูป (`multipart/form-data`) | 🔒 เจ้าของร้าน |
| `PUT` | `/api/ResImage/update/{id}` | เปลี่ยนรูป (ลบของเก่าบน Cloudinary) | 🔒 เจ้าของร้าน |
| `DELETE` | `/api/ResImage/{id}` | ลบรูป (ลบบน Cloudinary ด้วย) | 🔒 เจ้าของร้าน |

### 📍 อื่น ๆ

| Method | Path | รายละเอียด |
|---|---|---|
| `POST` | `/api/ManagerLocation/set-location` | ตั้งพิกัดร้าน (บันทึกลง `shop_location.json`) |
| `GET` | `/api/ManagerLocation/get-location` | ดึงพิกัดร้าน |
| `GET` | `/api/Print/print/{billId}?employeeName=` | พิมพ์ใบเสร็จ (ESC/POS) |
| `GET` | `/api/Test/check-db` | ทดสอบการเชื่อมต่อฐานข้อมูล |
| `GET` | `/api/Test/print-test` | ทดสอบพิมพ์ข้อความภาษาไทย (Windows-874) ไปยังเครื่องพิมพ์ |

> ℹ️ `TestDbControllers.cs` ประกอบด้วย class ชื่อ `TestController` → route จึงเป็น `/api/Test` ไม่ใช่ `/api/TestDbControllers`

---

## SignalR

Hub ที่ `/tableStatusHub` (คลาส `tableStatusHub`) — ใช้ส่งอัปเดตสถานะโต๊ะ/ออเดอร์/บิล/เมนูแบบ real-time ไปยังทุก client (`Clients.All`)

### เชื่อมต่อ (Angular)

```ts
const connection = new signalR.HubConnectionBuilder()
  .withUrl("http://localhost:5277/tableStatusHub")
  .build();

await connection.start();
```

### เมธอดที่ Client เรียกได้

| เมธอด | รายละเอียด |
|---|---|
| `JoinTableRoom()` | เข้าร่วม group `TableRoom` |
| `LeaveTableRoom()` | ออกจาก group `TableRoom` |
| `JoinBillRoom(billId)` | เข้าร่วม group `Bill_{billId}` (รับข้อมูลบิลเฉพาะใบ) |
| `SendToCustomerDisplay(data)` | ส่งข้อมูลไปยังจอแสดงผลหน้าลูกค้า (event `ShowCustomerDisplay`) |
| `ClearCustomerDisplay()` | สั่งล้างจอแสดงผลหน้าลูกค้า |
| `UpdateDiscount()` | บรอดแคสต์สัญญาณแจ้งเตือนมีส่วนลดใหม่ |

### Event ที่ Server ส่งกลับมา

| Event | Payload | เกิดเมื่อ |
|---|---|---|
| `UpdateTable` | `{ tableId, status }` | โต๊ะเปลี่ยนสถานะ (จอง / เช็คอิน / ปิดบิล / เปลี่ยนโต๊ะ) |
| `UpdateBill` | `{ billId, status, paymentId }` | บิลถูกปิด (`status` = `CLOSED`) |
| `NewKitchenOrder` | `orderId` | มีออเดอร์ใหม่เข้าครัว |
| `OrderStatusUpdated` | `{ orderId, status, billId }` | สถานะออเดอร์เปลี่ยน |
| `MenuUpdated` | — | เมนูถูกเพิ่ม/แก้ไข |
| `UpdateDiscount` | — | ส่วนลดถูกเพิ่ม/แก้ไข/ลบ |
| `UpdateResImage` | — | รูปภาพร้านถูกเพิ่ม/แก้ไข/ลบ |
| `UpdateResConfig` | config object | ค่าตั้งค่าร้านถูกแก้ไข |
| `ShowCustomerDisplay` | object (กำหนดเอง) | ส่งข้อมูลไปจอหน้าลูกค้า |
| `ClearCustomerDisplay` | — | สั่งล้างจอหน้าลูกค้า |

> ℹ️ `SendToCustomerDisplay` / `ClearCustomerDisplay` / `UpdateDiscount` ใน hub จะบรอดแคสต์ไปทั้ง `Clients.All` — ตอนนี้ยังไม่ได้ใช้ group `Bill_{billId}` ในการส่งจริง

---

## การพิมพ์ใบเสร็จ / บิลครัว

ระบบพิมพ์ผ่าน **ESC/POS over raw TCP** ไปยังเครื่องพิมพ์ thermal 80mm ที่ `127.0.0.1:9100`

### ขั้นตอนการพิมพ์

1. วาดเอกสารเป็น bitmap ด้วย **SkiaSharp** (ใช้ฟอนต์ `Tahoma`, กว้าง 576 px = 80mm @ 203dpi)
2. แปลง bitmap เป็น raster bit 1-bit ด้วยสูตร luminance (`0.3R + 0.59G + 0.11B < 128` → สีดำ)
3. ห่อด้วยคำสั่ง ESC/POS แล้วส่งผ่าน `TcpClient`

| ไบต์ | ความหมาย |
|---|---|
| `0x1B 0x40` | Reset เครื่องพิมพ์ |
| `0x1D 0x76 0x30` | สั่งพิมพ์ภาพแบบ raster (GS v 0) |
| `0x1B 0x64 0x03` | เดินกระดาษ 3 บรรทัด |
| `0x1D 0x56 0x42 0x00` | ตัดกระดาษ |

### ใบเสร็จ (`PrintController`)

`GET /api/Print/print/{billId}?employeeName=` — พิมพ์ชื่อร้าน, เลขที่ใบเสร็จ, เวลาเปิด/ปิดบิล, โต๊ะ, จำนวนผู้ใหญ่/เด็ก, รายการที่ซื้อเพิ่ม, ค่าปรับ, ส่วนลด, ยอดรวม, วิธีชำระเงิน, ชื่อพนักงาน

### บิลครัว (`OrderController`)

พิมพ์อัตโนมัติโดย API เอง (ไม่ต้องรอหน้าจอครัวเปิด) ใน 2 จังหวะ:

- `POST /api/Order/checkout` — เมื่อสั่งหน้าร้าน
- `POST /api/Booking/checkin` — เมื่อลูกค้ามาเช็คอินและมีออเดอร์ล่วงหน้าค้างอยู่

เนื้อหา: เลขที่บิล (`B00001`), วันที่ พ.ศ., โต๊ะ, รายการอาหาร (แยกรายการบุฟเฟต์ราคา 0 ออกจากรายการที่คิดเงินเพิ่ม), และ **QR Code สำหรับสั่งเสิร์ฟ** ซึ่งชี้ไปที่ `{FrontendBaseUrl}/serve-action?orderId={id}`

> 💡 ทดสอบได้โดยใช้ **Hercules** (ESC/POS simulator) ฟังพอร์ต 9100 หรือเรียก `GET /api/Test/print-test`

---

## การชำระเงินผ่าน PromptPay

ใช้ผ่าน **InwCloud gateway** (`https://api.inwcloud.shop/v1/promptpay/`) โดยใช้ `API_KEY_PAYMENT` เป็น Bearer token

| เมธอด | Endpoint ภายนอก | ใช้ทำอะไร |
|---|---|---|
| `GeneratePromptPayQr(amount)` | `POST /v1/promptpay/generate` | สร้าง QR พร้อม `transactionId` และยอดเงิน (มีเศษสุ่มเพื่อใช้ track) |
| `CheckPaymentStatus(transactionId)` | `POST /v1/promptpay/check` | เช็คว่าโอนแล้วหรือยัง (`status` = `success`) |

### Flow การชำระเงิน

```
┌─ จองโต๊ะ ─────────────────────────────────────────┐
│ POST /api/Booking/create  → ได้ Deposit_Amount (50%)│
└────────────────────────────────────────────────────┘
                        ↓
┌─ ชำระค่ามัดจำ ───────────────────────────────────┐
│ POST /api/Payment/generate-qr  → qr_data           │
│ POST /api/Payment/check-status → ตรวจสถานะ        │
└────────────────────────────────────────────────────┘
                        ↓
┌─ เช็คอิน + สั่งอาหาร + ปิดบิล ────────────────────┐
│ POST /api/Booking/checkin                          │
│ POST /api/Order/checkout                           │
│ PUT  /api/Bill/close/{billId}  (จ่ายเงินสด)         │
└────────────────────────────────────────────────────┘
                        ↓
┌─ ชำระตอนเช็คเอาท์ (ถ้าจ่ายโอน) ───────────────────┐
│ POST /api/Payment/generate-checkout-qr              │
│   → amount = TotalAmount − Deposit_Amount           │
│ POST /api/Payment/verify-payment                    │
│   → บันทึก Payment, ปิดบิล, คืนโต๊ะ, แจ้ง SignalR  │
└────────────────────────────────────────────────────┘
```

> ⚠️ `generate-checkout-qr` จะคืน `400` ถ้ายอดสุทธิที่ต้องจ่าย ≤ 0 บาท (กรณีมัดจำครอบคลุมค่าบริการแล้ว)
>
> ⚠️ `verify-payment` จะเขียนลงตาราง `Payment` อีกครั้ง แม้ `close/{billId}` จะเขียนไปแล้ว — ควรระวังเรื่องข้อมูลซ้ำ

---

## ระบบลงเวลาทำงาน

### การตั้งพิกัดร้าน

```bash
POST /api/ManagerLocation/set-location
{ "Latitude": 16.2465, "Longitude": 103.2523 }
```

บันทึกลงไฟล์ `shop_location.json` (ผ่าน `ShopLocationService` ซึ่งใช้ `lock` กันเขียนพร้อมกัน)

### การลงเวลา

```bash
POST /api/Attendance/clock-in
{ "EmployeeId": 1, "Latitude": 16.2465, "Longitude": 103.2523 }
```

- ระบบคำนวณระยะทางจากร้านด้วยสูตร **Haversine** (`GeoHelper.GetDistance`)
- **ปฏิเสธถ้าอยู่ห่างเกิน 1,000 เมตร** (1 กม.) — คืน `400` พร้อมระยะทางที่วัดได้
- ป้องกันการลงเวลาเข้าซ้ำ (ถ้ามี `TimeLog` ที่ยังไม่มี `Time_out`)
- ข้อมูลบันทึกลงตาราง `TimeLog` (ไม่ใช่ไฟล์ JSON)

### การคำนวณรายได้

`GET /api/Attendance/income/{empId}` คำนวณแบบ **pro-rata**:

```
ชั่วโมงที่ทำจริง ÷ 13 ชม. (กะปกติ) × ค่าจ้างรายวัน   →  ไม่เกินค่าจ้างรายวัน
```

คืนค่า `DailyIncome` / `MonthlyIncome` / `TotalIncome` พร้อมรายละเอียดแต่ละวัน

> ⚠️ ระบบจะเตือนเมื่อทำงานน้อยกว่า 13 ชั่วโมง — "รายได้จะถูกคิดตามชั่วโมงจริง"

---

## Docker / Deploy

### Dockerfile (multi-stage)

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build      # Stage 1: build
WORKDIR /src
COPY ["*.csproj", "./"]
RUN dotnet restore "Buffet_Restaurant_Managment_System_API.csproj"
COPY . .
RUN dotnet publish "Buffet_Restaurant_Managment_System_API.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final   # Stage 2: runtime
RUN apt-get update && apt-get install -y icu-devtools
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "Buffet_Restaurant_Managment_System_API.dll"]
```

`icu-devtools` จำเป็นสำหรับการจัดรูปแบบวันที่/ตัวเลขแบบ `th-TH` และ timezone

### สิ่งที่ต้องทำก่อน Deploy ไป Railway

> ⚠️ **ปัญหาสำคัญ:** `Program.cs` เรียก `builder.WebHost.UseUrls("http://0.0.0.0:5277", "http://[::]:5277")` ซึ่งจะ **override** `ENV ASPNETCORE_URLS=http://+:8080` จาก Dockerfile ผมยืนยันแล้วด้วยการรันจริงว่าแอปยังฟังที่ 5277 แม้จะตั้ง `ASPNETCORE_URLS` เป็นค่าอื่น

แนวทางแก้ไข (เลือกอย่างใดอย่างหนึ่ง):

1. ลบบรรทัด `UseUrls` ออกจาก `Program.cs` แล้วใช้ `ASPNETCORE_URLS` / `PORT` ตามปกติ **หรือ**
2. เปลี่ยนเป็นอ่านค่าจาก environment ก่อน fallback:
   ```csharp
   var port = Environment.GetEnvironmentVariable("PORT") ?? "5277";
   builder.WebHost.UseUrls($"http://0.0.0.0:{port}", $"http://[::]:{port}");
   ```

ตั้งค่า environment variables บน Railway: `DB_*`, `CLOUDINARY_*`, `API_KEY_PAYMENT` และ `Jwt__Key` / `Jwt__Issuer` / `Jwt__Audience`

---

## ข้อควรระวัง

ข้อมูลเหล่านี้มาจากการอ่านโค้ดจริงทั้งหมด — ควรตรวจสอบก่อนนำขึ้น production

### 🔐 ความปลอดภัย

1. **JWT key ฝังอยู่ใน `appsettings.json`** (`Jwt:Key`) ซึ่งไฟล์นี้ถูก commit ขึ้น git — ควรย้ายไป `.env` / secret store
2. **Gmail App Password ฝังอยู่ใน `AuthController.cs`** (บรรทัด ~261) ในค่า `client.AuthenticateAsync(...)` — ควรย้ายไปอ่านจาก environment variable
3. **Endpoint ส่วนใหญ่ไม่มี `[Authorize]`** — เปิดให้เรียกได้โดยไม่ต้องยืนยันตัวตน (รวมถึง `getBill`, `getReceipt`, `create booking`, `close bill`) ควรเพิ่ม authorization policy ให้ครบ
4. **`booking/confirm` ใช้ URL ของ Frontend ที่ hardcode** (`https://buffet-restaurant-management-system.vercel.app/Checkin?...`) แทนที่จะใช้ `FrontendBaseUrl` — ต่างจากโค้ดส่วนอื่นที่ใช้ `GetFrontendBaseUrl()`

### 🐛 ข้อบกพร่องที่พบ

5. **`AuthController.reset-password` มีบั๊ก**: ในสาขา `else` โค้ด query `_context.Members` ซ้ำแทนที่จะเป็น `_context.Employee` (บรรทัด ~386) → การรีเซ็ตรหัสผ่านของ **พนักงาน** จะไม่ทำงาน (คืน 404) ทั้งที่ OTP ส่งได้ถูกต้อง
6. **`ResconfigController` ประกอบด้วย 2 คลาสในไฟล์เดียว** — คอนโทรลเลอร์จริงชื่อ `ResConfigController` (route `/api/ResConfig`) แต่ไฟล์ชื่อ `ResconfigController.cs`
7. **`OrderController.checkout` สร้างบิลใหม่ด้วยค่าคงที่** `Config_id = 30001, Emp_id = 1` เมื่อยังไม่มีบิล — ควรรับค่าจาก request
8. **โค้ดฝังราคาไว้ 2 จุดที่ไม่ตรงกัน**: `BookingController` มี `const PricePerAdult = 199m / PricePerChild = 99m` ที่**ไม่ได้ถูกใช้งานจริง** (ราคาจริงมาจากตาราง `Res_Config`) และ `PrintController` ใช้ค่า fallback `"ยินหนึ่งหมูกระทะ"`
9. **`AttendanceLogService` + `attendance_logs.json` เป็นโค้ดที่ไม่ถูกเรียกใช้** — ผมค้นหาทั้งโปรเจกต์แล้วพบเฉพาะในไฟล์ตัวเอง ระบบลงเวลาใช้ตาราง `TimeLog` แทนทั้งหมด
10. **`Buffet_Restaurant_Managment_System_API.http`** ยังชี้ไปที่ `/weatherforecast/` ซึ่งไม่มี controller นี้แล้ว — ไฟล์นี้เป็นตัวอย่าง request ที่ไม่ได้อัปเดต
11. **`MenuController` มี method `MenuExists` ที่ไม่ถูกเรียกใช้**
12. **`Microsoft.Services.Store.winmd`** เป็นไฟล์ binary ที่ถูก commit ขึ้นมาโดยไม่ตั้งใจ — ควรลบออกจาก repo

### 🧱 โครงสร้าง / tooling

13. **ไม่มี EF Core Migrations** ในโปรเจกต์ — ต้องสร้าง schema ของฐานข้อมูลด้วย SQL script ด้วยตนเอง (ไม่มีไฟล์ `.sql` ใน repo)
14. **ไม่มี test project และไม่มี CI workflow** (`.github/` ไม่มีอยู่) — ยังไม่มี automated test
15. **`Buffet_Restaurant_Managment_System_API.csproj.lscache`** เป็นไฟล์ cache ของ IDE ที่ถูก commit ขึ้นมาโดยไม่ตั้งใจ — ควรเพิ่มใน `.gitignore`

---

## สถานะปัจจุบัน

| หัวข้อ | สถานะ |
|---|---|
| Build | ✅ สำเร็จ — 0 error, 27 warning (NuGet TFM ของแพ็กเกจ rc) |
| REST API | ✅ ครบทุกโมดูล (16 controller) |
| SignalR | ✅ ทำงานที่ `/tableStatusHub` |
| พิมพ์ ESC/POS | ✅ ทำงานผ่าน TCP 9100 (ทดสอบด้วย Hercules) |
| PromptPay | ✅ เชื่อมต่อ InwCloud แล้ว (ต้องมี `API_KEY_PAYMENT`) |
| Cloudinary | ✅ อัปโหลดรูปโปรไฟล์ / เมนู / QR |
| EF Migrations | ❌ ไม่มี — ต้องสร้าง schema เอง |
| Automated tests | ❌ ไม่มี |
| CI/CD | ❌ ไม่มี (Dockerfile สำหรับ Railway รองรับ) |

