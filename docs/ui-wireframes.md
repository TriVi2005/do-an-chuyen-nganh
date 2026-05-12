# Wireframe UI — Ứng dụng quản lý danh mục đầu tư

## 1) Các màn hình chính
- Nhóm **tài khoản**: Đăng nhập / Đăng ký / Quên mật khẩu
- Nhóm **chức năng chính (sau đăng nhập)**: Dashboard / Danh mục / Thêm tài sản

## 2) Sơ đồ điều hướng (navigation)
```mermaid
flowchart TD
  A[Login] -->|Đăng nhập OK| D[Dashboard]
  A --> R[Register]
  A --> F[Forgot Password]
  R --> A
  F --> A

  D --> P[Portfolio List]
  P --> PC[Create Portfolio]
  P --> PD[Portfolio Detail]
  PD --> AA[Add Asset]
  D --> TV[Total Value]
  D --> AL[Asset Allocation]
  D --> TC[Trend Charts]
  D --> PM[Performance Metrics]
```

## 3) Wireframe (mô tả bố cục)

### 3.1 Login
- Tiêu đề
- Ô nhập: Email, Mật khẩu
- Nút: Đăng nhập
- Link: Đăng ký, Quên mật khẩu

### 3.2 Register
- Ô nhập: Họ tên, Email, Mật khẩu, Xác nhận mật khẩu
- Nút: Tạo tài khoản
- Link: Quay về Đăng nhập

### 3.3 Forgot Password
- Ô nhập: Email
- Nút: Gửi yêu cầu
- Link: Quay về Đăng nhập

### 3.4 Dashboard
- Header + thanh điều hướng
- Các khối hiển thị:
  - Tổng giá trị
  - Cơ cấu tài sản (biểu đồ minh hoạ)
  - Xu hướng theo thời gian (biểu đồ minh hoạ)
  - Chỉ số hiệu suất (bảng/tóm tắt)

### 3.5 Portfolio List
- Bảng danh mục: Tên, Ngày tạo, Tổng giá trị (minh hoạ)
- Nút: Tạo danh mục
- Click 1 dòng → xem chi tiết danh mục (trong bài này chỉ cần mô tả, chưa bắt buộc làm trang chi tiết)

### 3.6 Create Portfolio
- Ô nhập: Tên danh mục, Mô tả
- Nút: Lưu, Huỷ

### 3.7 Add Asset
- Chọn loại tài sản: Vàng / Chứng khoán / Bất động sản / Tiết kiệm
- Ô nhập (tối thiểu): Tên/mã, Số lượng/Số tiền, Giá mua/Giá trị, Ngày mua
- Nút: Lưu

## 4) File giao diện HTML
Các wireframe HTML tĩnh nằm trong thư mục `ui/`.

Mở `ui/index.html` để đi qua các màn hình.
