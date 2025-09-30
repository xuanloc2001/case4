# Ứng dụng Quản lý Thu Chi (QLTC)

Ứng dụng web quản lý thu chi cá nhân với 2 loại tài khoản: Admin và User.

## Tính năng

### Cho User (Người dùng thường):
- ✅ Đăng ký/Đăng nhập tài khoản
- ✅ Ghi chép thu nhập và chi tiêu
- ✅ Quản lý giao dịch (thêm, sửa, xóa)
- ✅ Xem báo cáo thu chi cá nhân theo ngày/tháng/năm
- ✅ Phân tích chi tiêu theo danh mục
- ✅ Biểu đồ xu hướng thu chi
- ✅ Quản lý hồ sơ cá nhân

### Cho Admin (Quản trị viên):
- ✅ Quản lý toàn bộ giao dịch của hệ thống
- ✅ Quản lý người dùng (thêm, sửa, xóa)
- ✅ Quản lý danh mục thu chi
- ✅ Xem báo cáo tổng quan toàn hệ thống
- ✅ Thống kê theo người dùng
- ✅ Biểu đồ phân tích tổng hợp

## Công nghệ sử dụng

### Backend:
- Node.js + Express.js
- SQLite Database
- JWT Authentication
- bcryptjs (mã hóa mật khẩu)
- express-validator (validation)

### Frontend:
- React 18
- React Router DOM
- Axios (HTTP client)
- Recharts (biểu đồ)
- date-fns (xử lý ngày tháng)
- react-toastify (thông báo)

## Cài đặt và chạy

### 1. Cài đặt dependencies

```bash
# Cài đặt tất cả dependencies
npm run install-all

# Hoặc cài đặt từng phần
npm install
cd server && npm install
cd ../client && npm install
```

### 2. Chạy ứng dụng

```bash
# Chạy cả frontend và backend
npm run dev

# Hoặc chạy riêng lẻ
npm run server  # Backend (port 5000)
npm run client  # Frontend (port 3000)
```

### 3. Truy cập ứng dụng

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## Tài khoản demo

- **Admin**: 
  - Username: `admin`
  - Password: `admin123`

- **User**: Đăng ký tài khoản mới

## Cấu trúc dự án

```
qltc/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── pages/         # Page components
│   │   ├── contexts/      # React contexts
│   │   └── ...
│   └── package.json
├── server/                # Node.js backend
│   ├── routes/           # API routes
│   ├── middleware/       # Express middleware
│   ├── database.js       # Database setup
│   └── package.json
└── package.json          # Root package.json
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Đăng ký
- `POST /api/auth/login` - Đăng nhập
- `GET /api/auth/me` - Lấy thông tin user hiện tại
- `PUT /api/auth/change-password` - Đổi mật khẩu

### Transactions
- `GET /api/transactions` - Lấy danh sách giao dịch
- `POST /api/transactions` - Tạo giao dịch mới
- `PUT /api/transactions/:id` - Cập nhật giao dịch
- `DELETE /api/transactions/:id` - Xóa giao dịch

### Categories
- `GET /api/categories` - Lấy danh sách danh mục
- `POST /api/categories` - Tạo danh mục mới (Admin only)
- `PUT /api/categories/:id` - Cập nhật danh mục (Admin only)
- `DELETE /api/categories/:id` - Xóa danh mục (Admin only)

### Users (Admin only)
- `GET /api/users` - Lấy danh sách users
- `POST /api/users` - Tạo user mới
- `PUT /api/users/:id` - Cập nhật user
- `DELETE /api/users/:id` - Xóa user

### Reports
- `GET /api/reports/personal` - Báo cáo cá nhân
- `GET /api/reports/overview` - Báo cáo tổng quan (Admin only)

## Database Schema

### Users
- id, username, email, password, role, created_at

### Categories
- id, name, type (income/expense), color, created_at

### Transactions
- id, user_id, category_id, amount, description, type, date, created_at, updated_at

## Tính năng nổi bật

1. **Phân quyền rõ ràng**: Admin và User có quyền hạn khác nhau
2. **Giao diện thân thiện**: UI/UX hiện đại, responsive
3. **Báo cáo chi tiết**: Biểu đồ, thống kê đa dạng
4. **Bảo mật**: JWT authentication, mã hóa mật khẩu
5. **Validation**: Kiểm tra dữ liệu đầu vào
6. **Pagination**: Phân trang cho danh sách dài

## Phát triển thêm

Có thể mở rộng thêm các tính năng:
- Export báo cáo ra PDF/Excel
- Thông báo nhắc nhở
- Mục tiêu tiết kiệm
- Chia sẻ báo cáo
- API cho mobile app
- Multi-language support

## License

MIT License
