# Wireframe UI — Ứng dụng Quản lý danh mục đầu tư

## 1) Màn hình chính
- **Auth**: Login / Register / Forgot Password
- **Sau đăng nhập**: Dashboard / Portfolio / Add Asset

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
- Logo/Title
- Input: Email, Password
- Button: Login
- Links: Register, Forgot Password

### 3.2 Register
- Inputs: Full name, Email, Password, Confirm password
- Button: Create account
- Link: Back to Login

### 3.3 Forgot Password
- Input: Email
- Button: Send reset link
- Link: Back to Login

### 3.4 Dashboard
- Header + navigation
- Cards:
  - Total Value
  - Asset Allocation (placeholder chart)
  - Trend Chart (placeholder)
  - Performance Metrics (table/summary)

### 3.5 Portfolio List
- Table danh mục: Name, Created date, Total value (placeholder)
- Button: Create Portfolio
- Click vào 1 dòng → Portfolio Detail

### 3.6 Create Portfolio
- Inputs: Portfolio name, Description
- Buttons: Save, Cancel

### 3.7 Add Asset
- Select: Asset type (Gold / Securities / Real Estate / Savings)
- Inputs (tối thiểu): Asset name/code, Quantity/Amount, Buy price/value, Date
- Button: Save

## 4) File giao diện HTML
Các wireframe HTML tĩnh nằm trong thư mục `ui/`:
- `ui/index.html`: trang menu link nhanh
- `ui/login.html`, `ui/register.html`, `ui/forgot-password.html`
- `ui/dashboard.html`, `ui/portfolio-list.html`, `ui/portfolio-create.html`, `ui/asset-add.html`

Mở file `ui/index.html` bằng trình duyệt để xem.
