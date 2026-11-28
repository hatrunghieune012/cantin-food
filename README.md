# App Canteen

Ứng dụng đặt món và quản lý hoạt động căn tin trường học. Sinh viên xem thực đơn và đặt món trước; nhân viên xử lý đơn và bán tại quầy; quản trị viên quản lý món, tài khoản và xem thống kê.

## Công nghệ xác minh trong mã nguồn

- **Frontend:** Expo SDK 54, React 19, React Native 0.81, TypeScript 5, React Native Web.
- **Backend:** Node.js, Express 5, JavaScript CommonJS.
- **Database:** MySQL, truy cập bằng `mysql2/promise`; schema được quản lý qua SQL migrations.
- **Lưu trữ trên thiết bị:** AsyncStorage, SecureStore; phiên web dùng `sessionStorage`.
- **Kiểm thử:** Node.js test runner; frontend có test cho logic TypeScript và backend có test API/migration cần MySQL.

## Chức năng hiện có

- **Sinh viên:** đăng ký, đăng nhập, cập nhật hồ sơ, xem/tìm món, giỏ hàng, chọn giờ nhận, đặt món, xem lịch sử và hủy đơn đang chờ.
- **Nhân viên:** xem và cập nhật trạng thái đơn, ghi nhận khách không đến nhận theo quy tắc hiện có, bán tại quầy và xem lịch sử bán.
- **Quản trị viên:** quản lý món, giá, ảnh, trạng thái bán và tồn kho; quản lý tài khoản/vai trò; xem thống kê.
- Backend xác thực phiên, phân quyền theo vai trò, lưu mật khẩu bằng bcrypt; xử lý đơn và tồn kho trong transaction, có mã chống tạo đơn trùng.

## Kiến trúc

```text
Expo app (Web / iOS / Android)
        │ HTTP JSON API
        ▼
Express 5 API ─────── MySQL
        │               └─ schema_migrations + dữ liệu nghiệp vụ
        └─ ảnh món tải lên (backend/uploads, lưu cục bộ)
```

Ứng dụng chọn URL API theo `EXPO_PUBLIC_API_URL` nếu được cấu hình. Web mặc định dùng hostname hiện tại ở cổng `3000`; mobile mặc định dùng `localhost:3000`, vì vậy điện thoại thật cần URL LAN có thể truy cập tới máy chạy API.

## Cấu trúc thư mục

```text
App.tsx                         Điểm vào và điều hướng giao diện
src/screens/                    Màn hình sinh viên, nhân viên, quản trị
src/components/                 Thành phần giao diện dùng chung
src/api.ts                      URL API và HTTP client
src/storage.ts                  Phiên và dữ liệu cục bộ
src/orderJournal.ts             Lưu trạng thái gửi đơn để xử lý retry
src/data/                       Dữ liệu/ánh xạ ảnh món ăn
assets/images/                  Ảnh món mẫu được dùng trong ứng dụng
backend/server.js               Express routes, xác thực và hồ sơ
backend/canteen.js              Quy tắc đơn hàng, giờ nhận, tồn kho, phân quyền
backend/db.js                   MySQL connection pool
backend/migrations/             Các thay đổi schema theo thứ tự
backend/scripts/                Migration và tạo admin
backend/test/                   Kiểm thử API và nâng cấp schema
test/                           Kiểm thử frontend
```

## Yêu cầu

- Node.js tương thích với Expo SDK 54 và npm.
- MySQL có quyền tạo database và tạo/thay đổi bảng cho lần migration đầu.
- Tạo database rỗng trước khi migration:

```sql
CREATE DATABASE app_canteen CHARACTER SET utf8mb4;
```

## Cài đặt và chạy

### Backend và MySQL

```powershell
cd backend
npm install
Copy-Item .env.example .env
```

Điền kết nối MySQL vào `backend/.env` (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`). Các biến giờ nhận món có mặc định trong mã là `CANTEEN_OPEN=07:00`, `CANTEEN_CLOSE=18:00`, `PICKUP_SLOT_MINUTES=15`, `PICKUP_LEAD_MINUTES=15`; `PORT` mặc định `3000`.

```powershell
npm run migrate
npm start
```

API chỉ mở cổng sau khi kết nối MySQL thành công. Để tạo admin ban đầu, điền các biến `ADMIN_NAME`, `ADMIN_STUDENT_CODE`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` trong `backend/.env`, sau đó chạy `npm run create-admin` từ thư mục `backend`. Không dùng tài khoản/mật khẩu mẫu trong mã nguồn.

### Frontend

Từ thư mục gốc:

```powershell
npm install
npm run web
```

Các lệnh khác: `npm start`, `npm run android`, `npm run ios`. Trên điện thoại thật, cấu hình trước khi chạy Expo bằng URL máy tính trong cùng mạng:

```powershell
$env:EXPO_PUBLIC_API_URL="http://<IP-may-tinh>:3000"
npm start
```

`.env.example` ở thư mục gốc ghi nhận biến `EXPO_PUBLIC_API_URL` tùy chọn. Expo nhúng biến có tiền tố `EXPO_PUBLIC_` vào ứng dụng client, vì vậy không đặt mật khẩu hoặc khóa bí mật ở đó.

## Kiểm tra

Frontend từ thư mục gốc:

```powershell
npm run typecheck
npm test
```

Backend từ `backend`:

```powershell
npm test
```

Test backend cần MySQL hoạt động và tài khoản có quyền tạo database. Chúng tạo database thử nghiệm riêng với tiền tố `canteen_test_`; kiểm tra các test trước khi chạy trên máy có dữ liệu cần giữ.

## Cấu hình và dữ liệu không commit

- `backend/.env` chứa thông tin cấu hình cục bộ; bắt đầu từ `backend/.env.example`.
- `.env` gốc chỉ dành cho URL API frontend tùy chọn; mẫu nằm trong `.env.example`.
- `.gitignore` loại dependencies, cache/build Expo, file log, upload cục bộ, môi trường và khóa ký khỏi Git. Các file này vẫn tồn tại trên máy.
- Ảnh món mẫu trong `assets/images/` là tài sản cần thiết và được commit; ảnh tải lên runtime trong `backend/uploads/` được ignore.
