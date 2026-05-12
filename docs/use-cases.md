# Mô tả Use Case — Ứng dụng quản lý danh mục đầu tư

## 1) Tổng quan
Trong phạm vi bài này, mình giả định người dùng là **nhà đầu tư cá nhân** và hệ thống tập trung vào các thao tác cơ bản: tạo tài khoản, tạo danh mục, thêm tài sản và xem tổng quan.

- **Người dùng (Actor):** Nhà đầu tư / Người dùng
- **Mục tiêu:** quản lý tài khoản, quản lý danh mục đầu tư, quản lý tài sản trong danh mục, và xem Dashboard.

### Giả định nhỏ
- Dữ liệu/biểu đồ trong wireframe chỉ để minh hoạ bố cục, chưa cần số liệu thật.
- Mỗi tài sản khi thêm vào danh mục có thông tin tối thiểu: tên/mã, số lượng/giá trị, ngày mua.

## 2) Danh sách use case
| Mã | Tên use case | Nhóm | Actor |
|---:|---|---|---|
| UC-01 | Đăng ký (Register) | Quản lý tài khoản | Người dùng |
| UC-02 | Đăng nhập (Login) | Quản lý tài khoản | Người dùng |
| UC-03 | Quên mật khẩu (Forgot Password) | Quản lý tài khoản | Người dùng |
| UC-04 | Tạo danh mục (Create Portfolio) | Quản lý danh mục | Người dùng |
| UC-05 | Xem danh mục (View Portfolio) | Quản lý danh mục | Người dùng |
| UC-06 | Thêm tài sản (Add Asset) | Quản lý tài sản | Người dùng |
| UC-06.1 | Thêm Vàng (Add Gold) | Quản lý tài sản | Người dùng |
| UC-06.2 | Thêm Chứng khoán (Add Securities) | Quản lý tài sản | Người dùng |
| UC-06.3 | Thêm Bất động sản (Add Real Estate) | Quản lý tài sản | Người dùng |
| UC-06.4 | Thêm Tiết kiệm (Add Savings) | Quản lý tài sản | Người dùng |
| UC-07 | Xem Dashboard | Dashboard | Người dùng |
| UC-07.1 | Xem Tổng giá trị (Total Value) | Dashboard | Người dùng |
| UC-07.2 | Xem Cơ cấu tài sản (Asset Allocation) | Dashboard | Người dùng |
| UC-07.3 | Xem Biểu đồ xu hướng (Trend Charts) | Dashboard | Người dùng |
| UC-07.4 | Xem Chỉ số hiệu suất (Performance Metrics) | Dashboard | Người dùng |

> Ghi chú: Trong sơ đồ, các use case con (UC-06.x, UC-07.x) có thể hiểu là **biến thể/chi tiết mở rộng** của use case cha.

---

## UC-01 — Đăng ký (Register)
**Mục tiêu:** tạo tài khoản mới để sử dụng hệ thống.

- **Actor:** Người dùng
- **Tiền điều kiện:** người dùng chưa đăng nhập; email chưa tồn tại.
- **Hậu điều kiện:** tài khoản được tạo; có thể đăng nhập.

**Luồng chính**
1. Người dùng mở màn hình Đăng ký.
2. Nhập họ tên, email, mật khẩu, xác nhận mật khẩu.
3. Nhấn **Đăng ký**.
4. Hệ thống kiểm tra hợp lệ dữ liệu.
5. Hệ thống tạo tài khoản.
6. Hệ thống thông báo đăng ký thành công (và/hoặc chuyển sang màn hình đăng nhập).

**Ngoại lệ / luồng thay thế**
- A1: Email đã tồn tại → báo lỗi, yêu cầu dùng email khác.
- A2: Mật khẩu không đạt yêu cầu/không khớp → báo lỗi.
- A3: Lỗi hệ thống/kết nối → báo lỗi và cho thử lại.

---

## UC-02 — Đăng nhập (Login)
**Mục tiêu:** xác thực để truy cập chức năng quản lý danh mục/tài sản.

- **Actor:** Người dùng
- **Tiền điều kiện:** đã có tài khoản.
- **Hậu điều kiện:** phiên đăng nhập hợp lệ; chuyển vào màn hình chính (Dashboard).

**Luồng chính**
1. Người dùng mở màn hình Đăng nhập.
2. Nhập email và mật khẩu.
3. Nhấn **Đăng nhập**.
4. Hệ thống xác thực thông tin.
5. Hệ thống tạo phiên đăng nhập.
6. Chuyển đến Dashboard.

**Ngoại lệ**
- A1: Sai email/mật khẩu → báo lỗi, cho nhập lại.
- A2: Tài khoản bị khóa/chưa kích hoạt (nếu có) → báo trạng thái.

---

## UC-03 — Quên mật khẩu (Forgot Password)
**Mục tiêu:** khôi phục mật khẩu khi quên.

- **Actor:** Người dùng
- **Tiền điều kiện:** email đã đăng ký.
- **Hậu điều kiện:** người dùng nhận hướng dẫn đặt lại (email/link/OTP).

**Luồng chính**
1. Người dùng chọn **Quên mật khẩu** tại màn hình đăng nhập.
2. Nhập email.
3. Nhấn **Gửi yêu cầu**.
4. Hệ thống tạo yêu cầu đặt lại và gửi hướng dẫn.
5. Người dùng đặt lại mật khẩu theo hướng dẫn.

**Ngoại lệ**
- A1: Email không tồn tại → báo lỗi (hoặc báo chung để tránh lộ thông tin).
- A2: Link/OTP hết hạn → yêu cầu gửi lại.

---

## UC-04 — Tạo danh mục (Create Portfolio)
**Mục tiêu:** tạo mới một danh mục đầu tư.

- **Actor:** Người dùng
- **Tiền điều kiện:** đã đăng nhập.
- **Hậu điều kiện:** danh mục mới được lưu và hiển thị trong danh sách.

**Luồng chính**
1. Người dùng vào màn hình Danh mục đầu tư.
2. Chọn **Tạo danh mục**.
3. Nhập tên danh mục, mô tả (tuỳ chọn).
4. Nhấn **Lưu**.
5. Hệ thống lưu danh mục.

**Ngoại lệ**
- A1: Thiếu tên danh mục → báo lỗi.
- A2: Trùng tên (nếu ràng buộc) → báo lỗi/đề xuất tên khác.

---

## UC-05 — Xem danh mục (View Portfolio)
**Mục tiêu:** xem danh sách danh mục và chi tiết 1 danh mục.

- **Actor:** Người dùng
- **Tiền điều kiện:** đã đăng nhập.
- **Hậu điều kiện:** hiển thị danh mục/tài sản trong danh mục.

**Luồng chính**
1. Người dùng mở màn hình Danh mục đầu tư.
2. Hệ thống hiển thị danh sách danh mục.
3. Người dùng chọn một danh mục.
4. Hệ thống hiển thị chi tiết danh mục (tài sản, giá trị...).

**Ngoại lệ**
- A1: Không có danh mục → hiển thị trạng thái rỗng + gợi ý tạo mới.

---

## UC-06 — Thêm tài sản (Add Asset)
**Mục tiêu:** thêm tài sản vào danh mục để theo dõi.

- **Actor:** Người dùng
- **Tiền điều kiện:** đã đăng nhập; đang xem chi tiết một danh mục.
- **Hậu điều kiện:** tài sản được thêm vào danh mục; số liệu dashboard cập nhật.

**Luồng chính (tổng quát)**
1. Người dùng vào chi tiết danh mục.
2. Chọn **Thêm tài sản**.
3. Chọn loại tài sản: Vàng / Chứng khoán / Bất động sản / Tiết kiệm.
4. Nhập thông tin tài sản (tối thiểu: tên/mã, số lượng/giá trị, ngày mua).
5. Nhấn **Lưu**.
6. Hệ thống lưu tài sản và tính toán giá trị.

**Ngoại lệ**
- A1: Dữ liệu không hợp lệ (số âm, thiếu trường) → báo lỗi.
- A2: Không tìm thấy mã chứng khoán (nếu có tra cứu) → báo lỗi/cho nhập thủ công.

### UC-06.1 — Thêm Vàng (Add Gold)
**Trường gợi ý:** loại vàng, trọng lượng, đơn vị, giá mua.

### UC-06.2 — Thêm Chứng khoán (Add Securities)
**Trường gợi ý:** mã CK, số lượng, giá mua, sàn.

### UC-06.3 — Thêm Bất động sản (Add Real Estate)
**Trường gợi ý:** địa chỉ, giá trị, diện tích, ngày mua.

### UC-06.4 — Thêm Tiết kiệm (Add Savings)
**Trường gợi ý:** ngân hàng, số tiền, lãi suất, kỳ hạn.

---

## UC-07 — Xem Dashboard
**Mục tiêu:** xem tổng quan giá trị và hiệu suất danh mục.

- **Actor:** Người dùng
- **Tiền điều kiện:** đã đăng nhập.
- **Hậu điều kiện:** dashboard hiển thị các chỉ số; người dùng có thể chọn xem theo từng danh mục (nếu có).

**Luồng chính**
1. Người dùng mở Dashboard.
2. Hệ thống tổng hợp dữ liệu danh mục/tài sản.
3. Hiển thị: Tổng giá trị, cơ cấu tài sản, biểu đồ xu hướng, chỉ số hiệu suất.

**Ngoại lệ**
- A1: Chưa có dữ liệu → hiển thị dashboard rỗng + hướng dẫn tạo danh mục/thêm tài sản.

### UC-07.1 — Tổng giá trị (Total Value)
Hiển thị tổng giá trị tài sản theo danh mục/toàn bộ.

### UC-07.2 — Cơ cấu tài sản (Asset Allocation)
Hiển thị tỉ trọng theo loại tài sản.

### UC-07.3 — Biểu đồ xu hướng (Trend Charts)
Hiển thị biến động theo thời gian (nếu chưa có dữ liệu lịch sử thì hiển thị khung minh hoạ).

### UC-07.4 — Chỉ số hiệu suất (Performance Metrics)
Hiển thị các chỉ số như lợi nhuận, % thay đổi, P/L theo danh mục.
