# 🍽️ Hôm Nay Ăn Gì? — Full-Stack Monorepo

**Hôm Nay Ăn Gì?** là hệ thống ứng dụng gợi ý món ăn thông minh giúp người dùng giải quyết nhanh câu hỏi quen thuộc mỗi ngày: đặt tiêu chí (bữa ăn, ngân sách, nguyên liệu sẵn có), bấm quay chọn món ngẫu nhiên, lưu danh sách yêu thích, xem lịch sử và tìm địa điểm ăn uống hoặc đặt món trực tiếp.

---

## 🌐 Đường dẫn triển khai thực tế (Live Demo)

- **Backend API:** https://homnayangi-api-mtfm.onrender.com
- **Web Admin Dashboard:** https://hom-nay-an-gi-admin.vercel.app

---

## 🏗️ Kiến trúc 3 tầng của hệ thống

Dự án được tổ chức theo mô hình **Monorepo** gồm 3 phân hệ độc lập giao tiếp qua RESTful API:

```text
HomNayAnGi-FullStack/
├── android-app/   # Ứng dụng di động cho người dùng cuối (Android)
├── backend/       # Máy chủ RESTful API & Cơ sở dữ liệu
└── web-admin/     # Trang quản trị hệ thống dành cho Admin
```

### 1. Tầng Ứng dụng Người dùng (`android-app/`)
- **Công nghệ:** Android Native (Kotlin, Gradle).
- **Chức năng chính:**
  - Quay chọn món ăn ngẫu nhiên theo bữa ăn, mức ngân sách và nguyên liệu.
  - Khám phá danh sách món ăn và xem chi tiết món.
  - Lưu món ăn yêu thích và theo dõi lịch sử quay/chọn món.
  - Kết nối nhanh sang Google Maps, GrabFood, ShopeeFood để tìm quán hoặc đặt món.

### 2. Tầng Máy chủ & Dữ liệu (`backend/`)
- **Công nghệ:** Node.js, Express, TypeScript, Prisma ORM, JWT, Zod.
- **Triển khai:** Render (`https://homnayangi-api-mtfm.onrender.com`).
- **Chức năng chính:**
  - Cung cấp hệ thống RESTful API cho cả ứng dụng Android và Web Admin.
  - Xác thực, phân quyền người dùng/quản trị viên bằng JWT & Bcrypt.
  - Quản lý dữ liệu món ăn, danh mục, người dùng và thống kê hệ thống thông qua Prisma ORM.

### 3. Tầng Quản trị Hệ thống (`web-admin/`)
- **Công nghệ:** React 18, TypeScript, Vite, Tailwind CSS, Recharts, Axios.
- **Triển khai:** Vercel (`https://hom-nay-an-gi-admin.vercel.app`).
- **Chức năng chính:**
  - Dashboard trực quan thống kê dữ liệu hệ thống.
  - Quản lý danh sách món ăn, danh mục và nội dung gợi ý (Thêm / Sửa / Xóa).
  - Quản lý tài khoản người dùng và cấu hình hệ thống.

---

## 🚀 Hướng dẫn chạy nhanh ở môi trường Local

### Backend API
```bash
cd backend
npm install
cp .env.example .env
npm run prisma:generate
npm run dev
```

### Web Admin
```bash
cd web-admin
npm install
cp .env.example .env
npm run dev
```

### Android App
1. Mở Android Studio và chọn **Open** thư mục `android-app`.
2. Đợi Gradle đồng bộ hoàn tất và nhấn **Run** trên máy ảo hoặc thiết bị thật.
