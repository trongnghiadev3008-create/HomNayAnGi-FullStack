<div align="center">

<img src="docs/images/app-logo.png" alt="Hôm Nay Ăn Gì? Logo" width="130" />

# HÔM NAY ĂN GÌ? (What To Eat Today) — Full-Stack Food Discovery & Gacha Platform

**Đồ Án Cuối Kỳ Môn Học — Viện Công nghệ Thông tin và Điện, Điện tử**  
**Trường Đại học Giao thông Vận tải TP. Hồ Chí Minh (UTH)**  
**Giảng viên hướng dẫn:** ThS. Trương Quang Tuấn

[![Status: Active](https://img.shields.io/badge/Status-Active-success?style=for-the-badge&logo=statuspage&logoColor=white)](https://homnayangi-api-mtfm.onrender.com/api/health)
[![Platform: Android | Web | REST API](https://img.shields.io/badge/Platform-Android%20%7C%20Web%20%7C%20REST%20API-0284c7?style=for-the-badge&logo=android&logoColor=white)](https://github.com/trongnghiadev3008-create/HomNayAnGi-FullStack)
[![Tech: Kotlin/Java | Node.js | React 18 | PostgreSQL](https://img.shields.io/badge/Tech-Kotlin%2FJava%20%7C%20Node.js%20%7C%20React%2018%20%7C%20PostgreSQL-d97706?style=for-the-badge&logo=typescript&logoColor=white)](#3-kiến-trúc-hệ-thống--sơ-đồ-trực-quan-mermaid-diagrams)
[![License: MIT](https://img.shields.io/badge/License-MIT-8b5cf6?style=for-the-badge)](LICENSE)

[**🌐 Trải nghiệm Web Admin**](https://hom-nay-an-gi-admin.vercel.app) • [**⚡ Kiểm tra Backend API**](https://homnayangi-api-mtfm.onrender.com) • [**📐 Tài liệu Phân tích Đề tài**](docs/01-de-tai-y-tuong-phan-tich.md)

</div>

---

## 📑 Mục lục

1. [Tổng quan & Đường dẫn vận hành thực tế (Production URLs)](#1-tổng-quan--đường-dẫn-vận-hành-thực-tế-production-urls)
2. [Cơ chế Gamification (Loot Box / Gacha 5 bậc độ hiếm)](#2-cơ-chế-gamification-loot-box--gacha-5-bậc-độ-hiếm)
3. [Kiến trúc hệ thống & Sơ đồ trực quan (Mermaid Diagrams)](#3-kiến-trúc-hệ-thống--sơ-đồ-trực-quan-mermaid-diagrams)
4. [Đặc tả RESTful API chính](#4-đặc-tả-restful-api-chính)
5. [Cấu trúc Monorepo & Hướng dẫn cài đặt (Getting Started)](#5-cấu-trúc-monorepo--hướng-dẫn-cài-đặt-getting-started)
6. [Giao diện thực tế & Thông tin nhóm thực hiện](#6-giao-diện-thực-tế--thông-tin-nhóm-thực-hiện)

---

## 1. Tổng quan & Đường dẫn vận hành thực tế (Production URLs)

### 1.1. Đặt vấn đề thực tiễn (Problem Statement)
Trong nhịp sống đô thị hiện đại, sinh viên và nhân viên văn phòng thường xuyên đối mặt với hiện tượng **quá tải lựa chọn (*Choice Overload* / *Decision Fatigue*)** trước câu hỏi lặp lại hằng ngày: *"Hôm nay ăn gì?"*. Các siêu ứng dụng giao đồ ăn (GrabFood, ShopeeFood) hay bản đồ đánh giá (Google Maps) tuy sở hữu kho dữ liệu lớn nhưng được thiết kế theo hướng thương mại tra cứu thụ động — buộc người dùng phải tự lướt qua hàng trăm gian hàng khi chưa định hình được món muốn ăn, gây tốn thời gian và dễ dẫn đến thói quen ăn lặp lại nhàm chán.

### 1.2. Giải pháp đề xuất (Proposed Solution)
**Hôm Nay Ăn Gì? (*What To Eat Today*)** là nền tảng gợi ý ẩm thực đa nền tảng phát triển theo kiến trúc **Full-Stack 3 tầng tách biệt (Decoupled 3-Tier Architecture)**, kết hợp giữa thuật toán lọc đa tiêu chí (nhóm bữa ăn, trần ngân sách, chế độ chay/mặn) và **cơ chế trò chơi hóa Gamification (Loot Box / Gacha ẩm thực)**:
- **Trải nghiệm mở hòm Gacha trên Android:** Biến quá trình chọn bữa ăn thành vòng quay mở hộp vật phẩm có hiệu ứng thị giác, phản hồi xúc giác và phân hạng **5 bậc độ hiếm**, kết nối trực tiếp sang **Google Maps, GrabFood, ShopeeFood** ngay sau khi chốt món.
- **Kho dữ liệu chuẩn hóa 365 món ăn Việt Nam:** Bao phủ 4 nhóm ẩm thực (*Bữa chính, Ăn vặt, Đồ uống, Món nhậu*) kèm giá tham khảo, điểm đánh giá, tọa độ và địa chỉ quán gợi ý thực tế tại TP. Hồ Chí Minh.
- **Đồng bộ đám mây & Quản trị thời gian thực:** Quản trị viên điều hành toàn bộ thực đơn 365 món, nhập/xuất dữ liệu JSON hàng loạt và theo dõi thống kê lượt quay hội viên thông qua **Web Admin Dashboard** mà không cần phát hành lại gói cài đặt APK.

### 1.3. Thông tin triển khai trực tuyến (Live Production Environment)

| Phân hệ triển khai | Nền tảng Cloud | Đường dẫn truy cập thực tế (Production URL) | Trạng thái |
| :--- | :--- | :--- | :---: |
| **Backend RESTful API** | Render Cloud | [`https://homnayangi-api-mtfm.onrender.com`](https://homnayangi-api-mtfm.onrender.com) | 🟢 Online |
| **API Health Check** | Render Cloud | [`https://homnayangi-api-mtfm.onrender.com/api/health`](https://homnayangi-api-mtfm.onrender.com/api/health) | 🟢 Online |
| **Web Admin Dashboard** | Vercel Edge | [`https://hom-nay-an-gi-admin.vercel.app`](https://hom-nay-an-gi-admin.vercel.app) | 🟢 Online |
| **Cloud Database** | Neon Serverless | PostgreSQL 16 (Managed Connection Pooling & SSL) | 🟢 Connected |
| **Mobile Application** | Android Native | Mã nguồn tại [`android-app/`](android-app/) (Signed Release APK) | 📱 Ready |

> [!IMPORTANT]
> **Tài khoản Quản trị viên (Admin Demo) phục vụ chấm điểm & trải nghiệm trên Web Admin:**
> - **URL đăng nhập:** [`https://hom-nay-an-gi-admin.vercel.app/login`](https://hom-nay-an-gi-admin.vercel.app/login)
> - **Email:** `admin@homnayangi.vn`
> - **Mật khẩu:** `Admin@123`
> - *Lưu ý vận hành:* Dịch vụ Backend triển khai trên gói Render Free có thể cần `15–25 giây` để đánh thức container (Cold Start) ở yêu cầu đầu tiên sau 15 phút nhàn rỗi.

---

## 2. Cơ chế Gamification (Loot Box / Gacha 5 bậc độ hiếm)

Hệ thống áp dụng thuật toán **Quay thưởng Gacha 2 pha có trọng số (Two-Phase Weighted Random Selection)** trên cả máy chủ Backend (`src/utils/gacha.ts`) và ứng dụng di động:
1. **Pha 1 — Lọc ứng viên & Quay bậc độ hiếm:** Lọc tập món ăn thỏa mãn điều kiện người dùng (`mainGroup`, `subCategory`, `maxPrice`, `isVegetarian`, `excludeIds`), chuẩn hóa lại tổng trọng số của các bậc độ hiếm hiện diện trong tập lọc và rút thăm bậc độ hiếm trúng thưởng.
2. **Pha 2 — Rút thăm đồng đều trong bậc:** Chọn ngẫu nhiên phân phối đều (*Uniform Random*) một món ăn thuộc bậc độ hiếm vừa quay trúng.

| Bậc độ hiếm (Rarity Tier) | Mã định danh | Tỷ lệ rơi chuẩn | Ngôn ngữ thị giác (Luxury Dark & Gold UI) | Đặc trưng nhóm món ăn |
| :--- | :---: | :---: | :--- | :--- |
| **Thường** | `THƯỜNG` (`COMMON`) | **55%** | Xám bạc tiêu chuẩn | Các món ăn quốc dân hằng ngày (Cơm tấm, Bánh mì, Xôi mặn...) |
| **Hiếm** | `HIẾM` (`RARE`) | **25%** | Xanh lam ánh kim | Món đặc trưng vùng miền, hương vị đổi gió (Bánh xèo, Gỏi cuốn...) |
| **Sử Thi** | `SỬ THI` (`EPIC`) | **12%** | Tím huyền bí | Món chế biến kỳ công, thương hiệu nổi tiếng (Bún bò Huế cố đô, Cơm gà xối mỡ...) |
| **Huyền Thoại** | `HUYỀN THOẠI` (`LEGENDARY`) | **6%** | Vàng kim Hoàng gia | Mỹ vị cao cấp, trải nghiệm ẩm thực đặc sắc (Phở bò Wagyu, Mì vịt tiềm...) |
| **Cổ Vật** | `CỔ VẬT` (`MYTHIC`) | **2%** | Đỏ hồng ngọc rực sáng | Tinh hoa ẩm thực hiếm gặp, phần thưởng độc đắc cho bữa tiệc đặc biệt |

---

## 3. Kiến trúc hệ thống & Sơ đồ trực quan (Mermaid Diagrams)

### 3.1. Phân tích kiến trúc 3 tầng (3-Tier System Architecture)

| Tầng kiến trúc (Layer) | Thành phần hệ thống | Ngăn xếp công nghệ (Tech Stack) | Trách nhiệm nghiệp vụ cốt lõi |
| :--- | :--- | :--- | :--- |
| **1. Client Layer**<br>*(Tầng Trình diễn & Tương tác)* | **Android Mobile App** (`android-app/`)<br>**Web Admin SPA** (`web-admin/`) | • **Mobile:** Kotlin, Jetpack Compose (Material 3), Navigation Compose, Retrofit 2, OkHttp 3, Coil, Firebase Auth & Google Sign-In.<br>• **Web Admin:** React 18, TypeScript, Vite 6, Tailwind CSS, Recharts, Axios, Lucide Icons. | • Cung cấp giao diện vòng quay Loot Box/Gacha, lọc khẩu vị/ngân sách, lưu yêu thích, lịch sử quay và mở nhanh Google Maps/GrabFood/ShopeeFood.<br>• Cung cấp bảng điều khiển Luxury Dark & Gold cho Admin thống kê KPI, biểu đồ độ hiếm, CRUD 365 món, Import JSON và quản lý hội viên. |
| **2. Application / API Layer**<br>*(Tầng Xử lý Nghiệp vụ & Bảo mật)* | **RESTful API Server** (`backend/`) | • **Runtime & Framework:** Node.js, Express.js, TypeScript.<br>• **Security & Validation:** JSON Web Token (`jsonwebtoken`), `bcryptjs`, `zod`, `helmet`, `cors`, `express-rate-limit`. | • Xác thực phi trạng thái bằng JWT (`verifyToken`) và kiểm soát phân quyền theo vai trò RBAC (`requireAdmin`).<br>• Đồng bộ tài khoản Firebase Auth sang hệ thống JWT nội bộ; thực thi Gacha Engine 2 pha; xử lý đồng bộ trạng thái bất biến (*Idempotent Sync*) và xóa tài khoản tuân thủ chuẩn Google Play. |
| **3. Data Persistence Layer**<br>*(Tầng Lưu trữ & Ánh xạ Dữ liệu)* | **ORM & Cloud RDBMS** (`backend/prisma/`) | • **ORM:** Prisma ORM v6 (`@prisma/client`).<br>• **Production DB:** Neon Serverless PostgreSQL.<br>• **Local Dev DB:** SQLite (`dev.db`) / PostgreSQL. | • Quản lý toàn vẹn dữ liệu quan hệ giữa 4 thực thể: `User`, `Food`, `Favorite`, `SpinHistory` với ràng buộc khóa ngoại `ON DELETE CASCADE`.<br>• Đánh chỉ mục (`@@index`) trên các trường lọc tần suất cao (`mainGroup`, `subCategory`, `rarity`, `price`, `isVegetarian`) và tự động nạp 365 món ăn chuẩn. |

---

### 3.2. Biểu đồ 1: Sơ đồ kiến trúc triển khai tổng thể (`flowchart TB`)

```mermaid
flowchart TB
    subgraph ClientLayer["📱💻 TẦNG GIAO DIỆN NGƯỜI DÙNG & QUẢN TRỊ (CLIENT LAYER)"]
        direction LR
        AndroidApp["📱 <b>Android Native App</b><br/>(Kotlin • Jetpack Compose • Retrofit 2)<br/>Vòng quay Gacha • Khám phá • Yêu thích"]
        WebAdmin["💻 <b>Web Admin Dashboard</b><br/>(React 18 • Vite • Tailwind • Recharts)<br/>Vercel: hom-nay-an-gi-admin.vercel.app"]
    end

    subgraph ExternalServices["☁️ DỊCH VỤ ĐỊNH DANH & LIÊN KẾT NGOÀI"]
        direction LR
        FirebaseAuth["🔐 <b>Firebase Authentication</b><br/>Google Sign-In / Email Auth<br/>Cấp định danh firebaseUid"]
        ExternalApps["🗺️ <b>Deep Links Đặt Món & Bản Đồ</b><br/>Google Maps • GrabFood • ShopeeFood"]
    end

    subgraph ApiLayer["⚙️ TẦNG MÁY CHỦ ỨNG DỤNG (RENDER CLOUD — EXPRESS API)"]
        direction TB
        SecurityGateway["🛡️ <b>API Security & Middlewares</b><br/>Helmet • CORS • Express Rate Limit<br/>Zod Schema Validation • JWT RBAC"]
        ExpressServices["🚀 <b>Business Logic & Controllers</b><br/>Auth Sync • 2-Phase Gacha Engine<br/>365-Food CRUD & Bulk JSON Import • Analytics"]
        PrismaClient["🧩 <b>Prisma ORM Client (v6)</b><br/>Type-safe Query Builder & Transaction"]
    end

    subgraph DataLayer["🗄️ TẦNG CƠ SỞ DỮ LIỆU ĐÁM MÂY (NEON SERVERLESS)"]
        PostgresDB[("🐘 <b>Neon PostgreSQL Database</b><br/>Bảng: User • Food (365 món)<br/>Favorite • SpinHistory")]
    end

    AndroidApp <-->|"1. Xác thực OAuth 2.0 / Google"| FirebaseAuth
    AndroidApp -.->|"Mở Intent chỉ đường / đặt món"| ExternalApps
    AndroidApp <-->|"2. HTTPS + JSON<br/>(Authorization: Bearer JWT)"| SecurityGateway
    WebAdmin <-->|"HTTPS + JSON<br/>(Admin Bearer JWT)"| SecurityGateway

    SecurityGateway --> ExpressServices
    ExpressServices --> PrismaClient
    PrismaClient <-->|"SSL Pooled Connection<br/>Parameterized SQL"| PostgresDB
```

---

### 3.3. Biểu đồ 2: Sơ đồ tuần tự luồng quay Gacha & đồng bộ lịch sử Cloud (`sequenceDiagram`)

```mermaid
sequenceDiagram
    autonumber
    actor User as 👤 Người dùng Android
    participant App as 📱 Android App<br/>(Compose + Retrofit)
    participant FB as 🔐 Firebase Auth
    participant API as ⚙️ Render Express API<br/>(/api/auth & /api/foods)
    participant Engine as 🎲 Server Gacha Engine<br/>(Prisma ORM)
    participant DB as 🐘 Neon PostgreSQL

    rect rgb(240, 249, 255)
        Note over User,DB: Giai đoạn 1: Đăng nhập & Đồng bộ định danh Cloud
        User->>App: Chọn Đăng nhập bằng Google (Google Sign-In)
        App->>FB: Xác thực thông tin tài khoản Google
        FB-->>App: Trả về FirebaseUser (firebaseUid, email, displayName)
        App->>API: POST /api/auth/firebase-sync { firebaseUid, email, name }
        API->>DB: Upsert bản ghi User & ánh xạ firebaseUid
        DB-->>API: Trả về thông tin User (id, role)
        API-->>App: 200 OK { token: JWT, user }
        App->>App: Lưu JWT vào TokenManager (AuthInterceptor)
    end

    rect rgb(254, 249, 195)
        Note over User,DB: Giai đoạn 2: Thiết lập bộ lọc, Quay Gacha & Lưu lịch sử đám mây
        User->>App: Chọn tiêu chí (Nhóm bữa, Ngân sách tối đa, Chay/Mặn) & nhấn "QUAY NGAY"
        App->>App: Kích hoạt hiệu ứng mở hòm Loot Box & Haptic Feedback
        App->>API: POST /api/foods/spin (Header: Bearer <JWT>)<br/>Body: { mainGroup, maxPrice, isVegetarian, timestampMillis }
        API->>API: optionalVerifyToken giải mã JWT -> xác định userId
        API->>Engine: Truy vấn tập món ăn ứng viên thỏa mãn bộ lọc
        Engine->>DB: SELECT * FROM "Food" WHERE price <= maxPrice AND ...
        DB-->>Engine: Danh sách ứng viên hợp lệ
        Engine->>Engine: Pha 1: Quay bậc độ hiếm (55/25/12/6/2%)<br/>Pha 2: Rút ngẫu nhiên 1 món trong bậc trúng thưởng
        API->>DB: Upsert bản ghi SpinHistory (userId, foodId, timestampMillis)
        DB-->>API: Xác nhận lưu SpinHistory thành công
        API-->>App: 200 OK { food, gacha: { rolledRarity, dropRate }, history }
        App-->>User: Hiển thị thẻ món trúng thưởng + Huy hiệu độ hiếm + Nút Bản đồ / Đặt món
    end
```

---

## 4. Đặc tả RESTful API chính

Toàn bộ API được phục vụ dưới tiền tố `/api` tại địa chỉ Production `https://homnayangi-api-mtfm.onrender.com`, trao đổi dữ liệu theo chuẩn `application/json` và xác thực qua HTTP Header `Authorization: Bearer <access_token>`.

| Nhóm nghiệp vụ | Method | Endpoint thực tế (kèm Alias tương thích) | Mô tả chức năng xử lý | Yêu cầu xác thực JWT |
| :--- | :---: | :--- | :--- | :---: |
| **Health** | `GET` | `/api/health` | Kiểm tra trạng thái sống của máy chủ API và kết nối cơ sở dữ liệu. | `Public` (Không) |
| **Auth**<br>(`/api/auth`) | `POST` | `/api/auth/register` | Đăng ký tài khoản hội viên mới bằng Email & mật khẩu (băm `bcryptjs`). | `Public` (Không) |
| **Auth** | `POST` | `/api/auth/login` | Đăng nhập hệ thống (User / Web Admin) và nhận chuỗi `JWT Access Token`. | `Public` (Không) |
| **Auth** | `POST` | `/api/auth/firebase-sync` | Đồng bộ định danh `firebaseUid` từ Firebase Auth Android và cấp JWT nội bộ. | `Public` (Không) |
| **Foods**<br>(`/api/foods`) | `GET` | `/api/foods` | Truy xuất danh sách 365 món ăn; hỗ trợ lọc `mainGroup`, `subCategory`, `rarity`, `isVegetarian`, `maxPrice`, `search` (bỏ dấu tiếng Việt). | `Public` (Không) |
| **Foods** | `GET` | `/api/foods/:id` | Lấy thông tin chi tiết của một món ăn và địa điểm nhà hàng gợi ý theo mã `id`. | `Public` (Không) |
| **Foods** | `POST` | `/api/foods` | Thêm mới một món ăn hoặc upsert danh sách món ăn vào PostgreSQL. | 🔒 `Bearer JWT` (`ADMIN`) |
| **Foods** | `POST` | `/api/foods/import`<br>*(hoặc `/api/foods/bulk`)* | Nhập và đồng bộ hàng loạt bộ dữ liệu 365 món ăn từ tệp JSON theo lô giao dịch (`$transaction`). | 🔒 `Bearer JWT` (`ADMIN`) |
| **Foods** | `PUT` | `/api/foods/:id`<br>*(hỗ trợ cả `PATCH`)* | Cập nhật thông tin món ăn (giá bán, độ hiếm, URL hình ảnh, địa chỉ quán). | 🔒 `Bearer JWT` (`ADMIN`) |
| **Foods** | `DELETE` | `/api/foods/:id` | Xóa vĩnh viễn một món ăn khỏi thực đơn hệ thống. | 🔒 `Bearer JWT` (`ADMIN`) |
| **Spins / Gacha**<br>(`/api/spins` & `/api/foods/spin`) | `POST` | `/api/foods/spin`<br>*(luồng `/api/spins`)* | Thực thi vòng quay Gacha 2 pha theo bộ lọc; tự động lưu bản ghi vào bảng `SpinHistory` nếu đính kèm Token hợp lệ. | 🔓 `Optional JWT`<br>*(Có Token sẽ lưu Cloud)* |
| **Spins / Gacha** | `GET` | `/api/user/history` | Truy xuất lịch sử các lượt quay Gacha (`USER` xem cá nhân, `ADMIN` xem nhật ký toàn hệ thống). | 🔒 `Bearer JWT` (`USER` / `ADMIN`) |
| **Favorites**<br>(`/api/favorites` & `/api/user/favorites`) | `GET` | `/api/user/favorites` | Lấy danh sách các món ăn đã đánh dấu yêu thích của người dùng hiện tại. | 🔒 `Bearer JWT` (`USER` / `ADMIN`) |
| **Favorites** | `POST` | `/api/user/favorites/:foodId` | Bật / tắt (*Toggle*) trạng thái yêu thích đối với một món ăn cụ thể. | 🔒 `Bearer JWT` (`USER` / `ADMIN`) |
| **Users & Admin**<br>(`/api/users`, `/api/user`, `/api/admin`) | `GET` | `/api/user/profile` | Lấy hồ sơ cá nhân kèm tổng số lượt quay Gacha và danh sách ID món yêu thích. | 🔒 `Bearer JWT` (`USER` / `ADMIN`) |
| **Users & Admin** | `POST` | `/api/user/sync-state` | Đồng bộ hàng loạt (*Idempotent Batch Sync*) danh sách yêu thích & lịch sử quay từ Android lên Cloud. | 🔒 `Bearer JWT` (`USER` / `ADMIN`) |
| **Users & Admin** | `DELETE` | `/api/user/account` | Xóa vĩnh viễn tài khoản và toàn bộ dữ liệu cá nhân (tuân thủ chính sách Data Safety của Google Play). | 🔒 `Bearer JWT` (`USER` / `ADMIN`) |
| **Users & Admin** | `GET` | `/api/admin/users`<br>*(quản trị `/api/users`)* | Liệt kê toàn bộ hội viên hệ thống kèm số lượt quay, món yêu thích và lượt mở hòm gần nhất. | 🔒 `Bearer JWT` (`ADMIN`) |
| **Users & Admin** | `GET` | `/api/admin/stats` | Tổng hợp KPI toàn hệ thống: tổng số món, hội viên, lượt quay, phân bổ 5 bậc độ hiếm và Top món trúng nhiều nhất. | 🔒 `Bearer JWT` (`ADMIN`) |

---

## 5. Cấu trúc Monorepo & Hướng dẫn cài đặt (Getting Started)

### 5.1. Cấu trúc thư mục dự án (Monorepo Directory Structure)

```text
HomNayAnGi-FullStack/
├── android-app/                        # 📱 PHÂN HỆ 1: Ứng dụng di động Android Native
│   ├── app/
│   │   ├── src/main/
│   │   │   ├── assets/foods.json       # Dữ liệu fallback ngoại tuyến 365 món ăn
│   │   │   ├── java/com/lttbdt/homnayangi/
│   │   │   │   ├── core/               # Theme Luxury Dark & Gold, Navigation, Haptic & Audio Utils
│   │   │   │   ├── data/               # Models, Retrofit ApiService, AuthInterceptor, Repository
│   │   │   │   ├── ui/auth/            # Màn hình Welcome, Login, Register, Google/Firebase Auth
│   │   │   │   ├── ui/spin/            # Màn hình Onboarding & Vòng quay Loot Box / Gacha
│   │   │   │   ├── ui/explore/         # Màn hình Khám phá, Lọc ngân sách, Chi tiết món, Yêu thích
│   │   │   │   └── ui/profile/         # Màn hình Hồ sơ hội viên & Lịch sử quay Gacha
│   │   │   └── AndroidManifest.xml     # Khai báo quyền Internet, Vị trí & Cấu hình ứng dụng
│   │   └── build.gradle.kts            # Cấu hình Jetpack Compose, Retrofit, Coil, Firebase SDK
│   └── settings.gradle.kts
│
├── backend/                            # ⚙️ PHÂN HỆ 2: Máy chủ RESTful API & Prisma ORM
│   ├── prisma/
│   │   ├── schema.prisma               # Định nghĩa 4 bảng quan hệ: User, Food, Favorite, SpinHistory
│   │   ├── foods_exact_365.json        # Bộ dữ liệu gốc chuẩn hóa 365 món ăn Việt Nam
│   │   └── seed.ts                     # Kịch bản khởi tạo tài khoản Admin & nạp 365 món ăn
│   ├── src/
│   │   ├── config/env.ts               # Quản lý biến môi trường an toàn
│   │   ├── lib/                        # Khởi tạo Prisma Client & cơ chế Auto-Seed khi khởi động
│   │   ├── middlewares/                # Xác thực JWT (verifyToken, requireAdmin) & Error Handler
│   │   ├── routes/                     # Định tuyến API: auth, food, user, admin
│   │   ├── utils/                      # Thuật toán Gacha 2 pha (gacha.ts) & Chuẩn hóa tiếng Việt
│   │   ├── app.ts                      # Cấu hình Express, Helmet, CORS, Rate Limiter
│   │   └── server.ts                   # Điểm khởi chạy HTTP Server
│   ├── .env.example                    # Mẫu cấu hình biến môi trường Backend
│   └── package.json
│
├── web-admin/                          # 💻 PHÂN HỆ 3: Hệ thống quản trị Web Admin (React SPA)
│   ├── public/                         # Tài nguyên tĩnh & tệp mẫu foods.json phục vụ Import
│   ├── src/
│   │   ├── components/                 # AdminLayout, FoodFormModal, ImportFoodsModal, RarityBadge
│   │   ├── context/                    # AuthContext (Quản lý phiên JWT) & ToastContext
│   │   ├── lib/axios.ts                # Axios Instance tự động đính kèm Bearer Token
│   │   ├── pages/                      # LoginPage, DashboardPage, FoodsPage, UsersPage
│   │   ├── services/api.ts             # Tầng gọi RESTful API tập trung
│   │   └── types/                      # Định nghĩa kiểu dữ liệu TypeScript đồng bộ với Backend
│   ├── .env.example                    # Mẫu biến môi trường VITE_API_URL
│   ├── vercel.json                     # Cấu hình định tuyến SPA trên Vercel
│   └── package.json
│
├── docs/                               # 📚 PHÂN HỆ 4: Tài liệu phân tích & Hình ảnh minh họa
│   ├── images/                         # Ảnh chụp giao diện thực tế Android App & Web Admin
│   └── 01-de-tai-y-tuong-phan-tich.md  # Tài liệu nghiên cứu đề tài, Persona, SWOT & đặc tả màn hình
│
├── .gitignore                          # Loại trừ node_modules, build artifacts, .env & keystore
└── README.md                           # Tài liệu kỹ thuật tổng thể của dự án
```

---

### 5.2. Hướng dẫn cài đặt & Khởi chạy cục bộ (Local Development Setup)

#### Yêu cầu môi trường tiên quyết (Prerequisites)
- **Node.js:** Phiên bản `>= 18.x` (khuyến nghị `v20 LTS`) và trình quản lý gói `npm`.
- **Cơ sở dữ liệu:** PostgreSQL `>= 15` (hoặc chuỗi kết nối Neon PostgreSQL; có thể đổi sang SQLite `file:./dev.db` khi phát triển nội bộ).
- **Android Development:** **Android Studio Ladybug (2024.2+)** trở lên, **JDK 11+**, Android SDK `API 28+` (Android 9.0 trở lên).

#### Bước 1: Sao chép kho mã nguồn Monorepo
```bash
git clone https://github.com/trongnghiadev3008-create/HomNayAnGi-FullStack.git
cd HomNayAnGi-FullStack
```

#### Bước 2: Khởi chạy phân hệ Backend RESTful API (`backend/`)
```bash
cd backend

# 1. Cài đặt các gói phụ thuộc
npm install

# 2. Tạo tệp cấu hình môi trường từ tệp mẫu
cp .env.example .env
```
Cập nhật chuỗi kết nối `DATABASE_URL` (PostgreSQL) và `JWT_SECRET` trong tệp `backend/.env`, sau đó khởi tạo lược đồ CSDL và nạp dữ liệu mẫu:
```bash
# 3. Sinh Prisma Client, đồng bộ bảng vào CSDL và nạp 365 món ăn + tài khoản Admin
npm run db:setup

# 4. Khởi chạy máy chủ phát triển tại http://localhost:4000
npm run dev
```

#### Bước 3: Khởi chạy phân hệ Web Admin Dashboard (`web-admin/`)
Mở một cửa sổ dòng lệnh mới tại thư mục gốc của dự án:
```bash
cd web-admin

# 1. Cài đặt các gói phụ thuộc
npm install

# 2. Thiết lập biến môi trường kết nối tới Backend API
cp .env.example .env
# Mặc định VITE_API_URL trỏ tới Cloud API Render, hoặc đổi thành http://localhost:4000/api khi chạy Local

# 3. Khởi chạy giao diện Web Admin tại http://localhost:5173
npm run dev
```

#### Bước 4: Biên dịch & Chạy ứng dụng di động Android (`android-app/`)
1. Mở **Android Studio** $\rightarrow$ chọn **Open** $\rightarrow$ trỏ đến thư mục `HomNayAnGi-FullStack/android-app`.
2. Đợi quá trình **Gradle Sync** tải đầy đủ các thư viện Jetpack Compose, Retrofit và Firebase SDK.
3. *(Tùy chọn)* Mặc định ứng dụng kết nối thẳng tới máy chủ đám mây `https://homnayangi-api-mtfm.onrender.com/api/` (khai báo tại `ApiClient.BASE_URL` trong `ApiService.kt`). Nếu muốn kiểm thử với Backend chạy trên máy tính cục bộ qua máy ảo Android Emulator, đổi `BASE_URL` thành `http://10.0.2.2:4000/api/`.
4. Chọn thiết bị thật (bật *USB Debugging*) hoặc máy ảo AVD và nhấn **Run (`Shift + F10`)**.

---

## 6. Giao diện thực tế & Thông tin nhóm thực hiện

### 6.1. Giao diện ứng dụng di động Android (Luxury Dark & Gold UI)

<div align="center">
  <img src="docs/images/android-ui-overview.png" alt="Tổng quan 10 màn hình ứng dụng Android Hôm Nay Ăn Gì" width="100%" />
  <p><em>Hình 1. Tổng quan luồng 10 màn hình chức năng trên ứng dụng di động Android.</em></p>
</div>

| Trang chủ & Hòm Gacha | Hiệu ứng mở hòm Loot Box | Kết quả trúng món (Huyền Thoại) |
| :---: | :---: | :---: |
| <img src="docs/images/android-home-gacha.png" alt="Trang chủ và Vòng quay Gacha" width="260" /> | <img src="docs/images/android-spinning.png" alt="Hiệu ứng đang quay Gacha" width="260" /> | <img src="docs/images/android-spin-result.png" alt="Kết quả trúng thưởng món ăn" width="260" /> |

| Khám phá & Lọc ngân sách | Chi tiết món & Liên kết đặt món | Biên niên lịch sử chọn món |
| :---: | :---: | :---: |
| <img src="docs/images/android-explore-filter.png" alt="Khám phá và Lọc ngân sách" width="260" /> | <img src="docs/images/android-food-detail.png" alt="Chi tiết món ăn và mở Google Maps GrabFood ShopeeFood" width="260" /> | <img src="docs/images/android-history.png" alt="Lịch sử quay và chọn món" width="260" /> |

---

### 6.2. Giao diện hệ thống quản trị Web Admin trên Vercel

| Báo cáo Tổng quan & Phân bổ 5 bậc độ hiếm Gacha (`/dashboard`) |
| :---: |
| <img src="docs/images/web-admin-dashboard.png" alt="Web Admin Dashboard Analytics" width="100%" /> |

| Quản trị Kho thực đơn 365 món ăn & Import JSON (`/foods`) | Quản lý Hội viên & Nhật ký lượt quay Cloud (`/users`) |
| :---: | :---: |
| <img src="docs/images/web-admin-foods-365.png" alt="Quản lý 365 món ăn trên Web Admin" width="100%" /> | <img src="docs/images/web-admin-users.png" alt="Quản lý Hội viên và Lượt quay Gacha" width="100%" /> |

---

### 6.3. Thông tin nhóm sinh viên thực hiện & Phân công nhiệm vụ

- **Trường:** Đại học Giao thông Vận tải TP. Hồ Chí Minh (UTH) — Viện Công nghệ Thông tin và Điện, Điện tử
- **Giảng viên hướng dẫn:** **ThS. Trương Quang Tuấn**

| STT | Họ và tên | MSSV | Vai trò & Hạng mục phụ trách chính | GitHub Profile |
| :-: | :--- | :---: | :--- | :--- |
| **1** | **Lương Trọng Nghĩa** | `087206014598` | **Nhóm trưởng • Full-Stack Architect & Mobile Lead**<br>Thiết kế kiến trúc tổng thể, phát triển ứng dụng Android (Kotlin/Jetpack Compose), tích hợp Firebase Auth/Google Sign-In, Retrofit REST Client, cơ chế Gacha & đóng gói Release APK. | [@trongnghiadev3008-create](https://github.com/trongnghiadev3008-create) |
| **2** | **Trần Cao Thịnh** | `066206014460` | **UI/UX Designer & Web Admin Frontend Engineer**<br>Thiết kế hệ thống giao diện Luxury Dark & Gold trên Figma, phát triển trang quản trị React 18 + TypeScript + Tailwind CSS + Recharts và triển khai lên Vercel. | [@cthinh06](https://github.com/cthinh06) |
| **3** | **Trần Quốc Kha** | `074206003186` | **Backend, Database Engineer & QA/Documentation**<br>Xây dựng RESTful API Node.js/Express/Prisma, thiết kế CSDL Neon PostgreSQL, chuẩn hóa bộ dữ liệu 365 món ăn Việt Nam, triển khai Render, kiểm thử tích hợp & biên soạn báo cáo. | [@tranquockha](https://github.com/trongnghiadev3008-create/HomNayAnGi-FullStack/graphs/contributors) |

---

## 📄 Giấy phép (License)

Dự án được phát hành theo giấy phép **MIT License** phục vụ mục đích học tập, nghiên cứu học thuật và trình bày đồ án cuối kỳ môn học tại **Trường Đại học Giao thông Vận tải TP. Hồ Chí Minh (UTH)**.
