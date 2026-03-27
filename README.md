# Hệ Thống Quản Lý Nhà Hàng

## Giới thiệu

Dự án xây dựng hệ thống quản lý nhà hàng hoàn chỉnh gồm 2 phần:
- **Backend**: RESTful API với Node.js + Express + MongoDB
- **Frontend**: HTML/CSS/JavaScript, giao tiếp với BE qua API

---

## Công nghệ sử dụng

| Phần | Công nghệ |
|------|-----------|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB (Mongoose ODM) |
| Xác thực | JWT, bcrypt, Google OAuth2 |
| Validate | express-validator |
| Upload file | multer |
| Gửi email | nodemailer |
| Import Excel | exceljs |
| Frontend | HTML5, CSS3, Vanilla JavaScript |

---

## Cấu trúc thư mục

```
QuanLyNhaHang/
│
│  ██████████████████████████████████████████
│  ██              BACKEND                 ██
│  ██████████████████████████████████████████
│
├── app.js                  ← Khởi tạo Express, đăng ký routes, kết nối MongoDB
├── bin/www                 ← Entry point, khởi động HTTP server (port 3000)
├── package.json            ← Khai báo dependencies
│
├── routes/                 ← [BE] Định tuyến API, nhận request → xử lý → trả JSON
│   ├── auth.js             ← POST /api/v1/auth/login|register|logout|google|forgotpassword
│   ├── users.js            ← GET/POST/PUT/DELETE /api/v1/users
│   ├── roles.js            ← GET/POST/PUT/DELETE /api/v1/roles
│   ├── categories.js       ← GET/POST/PUT/DELETE /api/v1/categories
│   ├── menuItems.js        ← GET/POST/PUT/DELETE /api/v1/menu-items + upload ảnh
│   ├── tables.js           ← GET/POST/PUT/DELETE /api/v1/tables
│   ├── customers.js        ← GET/POST/PUT/DELETE /api/v1/customers
│   ├── reservations.js     ← GET/POST/PUT/DELETE /api/v1/reservations + confirm/checkin
│   ├── orders.js           ← GET/POST/PUT/PATCH /api/v1/orders + place/approve-payment
│   ├── invoices.js         ← GET/POST /api/v1/invoices + preview
│   ├── payments.js         ← GET /api/v1/payments
│   ├── discounts.js        ← GET/POST/PUT/DELETE /api/v1/discounts + check
│   ├── products.js         ← GET/POST/PUT/DELETE /api/v1/products
│   ├── inventories.js      ← GET/POST /api/v1/inventories + add/remove-stock
│   ├── carts.js            ← GET/POST /api/v1/carts + add/remove/decrease
│   ├── uploads.js          ← POST /api/v1/upload (ảnh, Excel)
│   ├── import.js           ← POST /api/v1/import/users (Excel)
│   └── seed.js             ← POST /api/v1/seed (dữ liệu mẫu)
│
├── services/               ← [BE] Xử lý logic nghiệp vụ
│   └── users.js            ← CreateAnUser, FindUserByUsername, CompareLogin, GetUserById
│
├── schemas/                ← [BE] Mongoose Schema — cấu trúc collection MongoDB
│   ├── users.js            ← username, password, email, role, loginCount, lockTime
│   ├── roles.js            ← name: admin | nhanvien | user
│   ├── categories.js       ← name, slug
│   ├── menuItems.js        ← name, price, category, image, stock, isAvailable
│   ├── tables.js           ← number, capacity, status: available | occupied
│   ├── customers.js        ← name, phone, email
│   ├── reservations.js     ← customerName, phone, table, reservationDate, status
│   ├── orders.js           ← table, customer, status, paymentMethod, discountCode
│   ├── orderDetails.js     ← order, menuItem, quantity, price, note
│   ├── invoices.js         ← order, totalAmount, discount, finalAmount, paymentMethod
│   ├── payments.js         ← invoice, method, amount, status
│   ├── discounts.js        ← code, type, value, minOrderValue, startDate, expiryDate
│   ├── products.js         ← title, sku, price, category, images
│   ├── inventories.js      ← product, stock, reserved, soldCount
│   └── carts.js            ← user, products[]
│
├── utils/                  ← [BE] Middleware và tiện ích dùng chung
│   ├── authHandler.js      ← CheckLogin (xác thực JWT), CheckRole (phân quyền role)
│   ├── validatorHandler.js ← Validate request body (express-validator)
│   ├── mailHandler.js      ← Gửi email: forgot password, xác nhận đặt bàn
│   ├── uploadHandler.js    ← Cấu hình multer: upload ảnh và Excel
│   ├── discountHelper.js   ← Tính toán và kiểm tra mã giảm giá
│   ├── IDHandler.js        ← Tạo ID tùy chỉnh
│   └── data.js             ← Dữ liệu tĩnh
│
├── uploads/                ← [BE] Lưu file upload (ảnh món ăn, file Excel...)
│
│  ██████████████████████████████████████████
│  ██              FRONTEND                ██
│  ██████████████████████████████████████████
│
└── public/                 ← [FE] Giao diện người dùng, gọi API từ BE để hiển thị
    ├── index.html          ← Trang đăng nhập / đăng ký (gọi POST /api/v1/auth/login)
    ├── home.html           ← Trang khách hàng: xem thực đơn, thêm giỏ, gọi món, đặt bàn
    ├── dashboard.html      ← Trang quản lý dành cho admin và nhân viên
    ├── js/
    │   ├── api.js          ← Cấu hình API base URL, hàm apiFetch(), authHeaders()
    │   └── dashboard.js    ← Toàn bộ logic dashboard: CRUD bàn, món, đơn, hóa đơn...
    └── stylesheets/
        └── style.css       ← CSS toàn bộ giao diện (layout, modal, table, badge...)
```

---

## Các API chính

### Authentication — `/api/v1/auth`
| Method | Endpoint | Mô tả |
|--------|----------|-------|
| POST | `/register` | Đăng ký tài khoản mới |
| POST | `/login` | Đăng nhập, trả về JWT token |
| POST | `/google` | Đăng nhập bằng Google OAuth |
| GET | `/me` | Lấy thông tin user đang đăng nhập |
| POST | `/logout` | Đăng xuất |
| POST | `/changepassword` | Đổi mật khẩu |
| POST | `/forgotpassword` | Gửi email reset mật khẩu |
| POST | `/resetpassword/:token` | Đặt lại mật khẩu |

### Thực đơn — `/api/v1/menu-items`
| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/` | Lấy danh sách món ăn |
| GET | `/:id` | Lấy chi tiết món |
| POST | `/` | Thêm món mới |
| POST | `/upload-image` | Upload ảnh món ăn |
| PUT | `/:id` | Cập nhật món |
| DELETE | `/:id` | Xóa món (soft delete) |

### Đơn hàng — `/api/v1/orders`
| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/` | Danh sách đơn hàng |
| GET | `/:id` | Chi tiết đơn + danh sách món |
| POST | `/place` | Khách đặt món từ trang web |
| POST | `/` | Nhân viên tạo đơn |
| POST | `/:id/items` | Thêm món vào đơn |
| PUT | `/:id/confirm` | Xác nhận đơn pending → open |
| PUT | `/:id/cancel` | Huỷ đơn |
| PUT | `/:id/close` | Đóng đơn |
| PATCH | `/:id/request-payment` | Khách yêu cầu thanh toán |
| PATCH | `/:id/approve-payment` | Nhân viên duyệt thanh toán |

### Đặt bàn — `/api/v1/reservations`
| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/` | Danh sách đặt bàn |
| POST | `/` | Tạo đặt bàn mới |
| PUT | `/:id/confirm` | Xác nhận + gán bàn + gửi email |
| PUT | `/:id/checkin` | Check-in khách đến |
| PUT | `/:id/cancel` | Huỷ đặt bàn |
| PUT | `/:id/no-show` | Đánh dấu khách không đến |

### Hóa đơn — `/api/v1/invoices`
| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/` | Danh sách hóa đơn |
| GET | `/:id` | Chi tiết hóa đơn |
| POST | `/preview` | Xem tạm tính trước khi xuất |
| POST | `/` | Xuất hóa đơn + xác nhận thanh toán |

### Mã giảm giá — `/api/v1/discounts`
| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/` | Danh sách mã giảm giá |
| POST | `/` | Tạo mã mới |
| POST | `/check` | Kiểm tra và tính giá trị mã |
| PUT | `/:id` | Cập nhật mã |
| PATCH | `/:id/toggle` | Bật/tắt mã |
| DELETE | `/:id` | Xóa mã |

---

## Chức năng theo vai trò

### Admin
- Quản lý toàn bộ: users, roles, bàn, thực đơn, danh mục, khách hàng
- Xem và xử lý đơn hàng, hóa đơn, thanh toán
- Tạo và quản lý mã giảm giá
- Import users từ Excel
- Xem thống kê tổng quan

### Nhân viên (nhanvien)
- Quản lý bàn, đặt bàn, đơn hàng
- Xác nhận và duyệt thanh toán
- Xem hóa đơn

### Khách hàng (user)
- Xem thực đơn, lọc theo danh mục
- Thêm món vào giỏ, gọi món
- Đặt bàn trước
- Yêu cầu thanh toán (tiền mặt hoặc chuyển khoản)

---

## Luồng nghiệp vụ chính

### Khách đến nhà hàng
```
Chọn bàn → Xem thực đơn → Thêm vào giỏ → Gọi món
→ Nhân viên xác nhận đơn → Phục vụ
→ Khách yêu cầu thanh toán → Nhân viên duyệt → Xuất hóa đơn → Giải phóng bàn
```

### Đặt bàn trước
```
Khách điền form đặt bàn → Nhân viên xác nhận + gán bàn → Gửi email xác nhận
→ Khách đến → Check-in → Tạo đơn hàng tự động
```

---

## Cài đặt và chạy

```bash
# Cài dependencies
npm install

# Chạy server (port 3000)
npm start
```

Truy cập: `http://localhost:3000`

### Tài khoản mặc định (sau khi seed)

Chạy seed data trước:
```
POST http://localhost:3000/api/v1/seed
```

| Username | Password | Vai trò |
|----------|----------|---------|
| admin | Admin@123 | Admin |
| nhanvien1 | Staff@123 | Nhân viên |

---

## Yêu cầu môi trường

- Node.js >= 18
- MongoDB đang chạy tại `localhost:27017`
- Database name: `DACKNHAHANG`
