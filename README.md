# Hệ Thống Quản Lý Sản Phẩm & Bán Hàng (Product Management System)

Dự án được phát triển bằng **ASP.NET Core 9.0 MVC**, cung cấp giải pháp quản lý sản phẩm, đơn hàng và thanh toán trực tuyến tích hợp cho doanh nghiệp.

## 🚀 Tính năng chính

### 👤 Khu vực Khách hàng (Customer Area)
- **Duyệt sản phẩm**: Xem danh sách sản phẩm theo danh mục, xem chi tiết sản phẩm.
- **Giỏ hàng (Shopping Cart)**: Thêm/xóa sản phẩm, cập nhật số lượng, lưu trữ phiên làm việc qua Session.
- **Thanh toán trực tuyến**: Tích hợp cổng thanh toán **Stripe** an toàn và nhanh chóng.
- **Quản lý đơn hàng**: Theo dõi lịch sử đơn hàng cá nhân và trạng thái vận chuyển.
- **Hóa đơn PDF**: Tự động tạo và tải hóa đơn PDF sau khi thanh toán thành công (sử dụng QuestPDF).
- **Email thông báo**: Nhận email xác nhận đơn hàng qua MailKit.

### 🛡️ Khu vực Quản trị (Admin Area)
- **Dashboard**: Thống kê tổng quan về doanh thu, số lượng đơn hàng và người dùng.
- **Quản lý danh mục (Category)**: Thêm, sửa, xóa các danh mục sản phẩm.
- **Quản lý sản phẩm (Product)**: Quản lý thông tin chi tiết, hình ảnh và tồn kho.
- **Quản lý người dùng**: Phân quyền và quản lý tài khoản hệ thống.
- **Báo cáo**: Xuất dữ liệu báo cáo (hỗ trợ Excel qua EPPlus).

### 💼 Khu vực Quản lý (Manager Area)
- **Quản lý đơn hàng**: Tiếp nhận và cập nhật trạng thái đơn hàng (Processing, Shipped, Cancelled...).
- **Dashboard riêng**: Theo dõi các chỉ số vận hành quan trọng.

## 🛠️ Công nghệ sử dụng

- **Backend**: .NET 9.0 (ASP.NET Core MVC)
- **Database**: SQL Server với Entity Framework Core (Code First)
- **Identity**: ASP.NET Core Identity (Phân quyền Role-based)
- **Thanh toán**: Stripe API, PayPal SDK
- **Báo cáo & File**: QuestPDF (PDF), EPPlus (Excel)
- **Giao diện**: Razor Pages, Bootstrap 5, CSS/JS tùy chỉnh
- **Khác**: MailKit (Email), DotNetEnv (Quản lý biến môi trường)

## 📋 Luồng hoạt động (Workflow)

1. **Khách hàng**: Đăng ký/Đăng nhập -> Chọn sản phẩm -> Thêm vào giỏ hàng -> Thanh toán qua Stripe -> Nhận email & Hóa đơn PDF.
2. **Hệ thống**: Ghi nhận đơn hàng -> Trừ tồn kho -> Gửi thông báo cho Manager.
3. **Manager**: Kiểm tra đơn hàng -> Chuyển trạng thái sang "Processing" -> "Shipped".
4. **Admin**: Theo dõi hiệu quả kinh doanh qua Dashboard -> Quản lý kho hàng và danh mục.

## ⚙️ Hướng dẫn cài đặt và chạy

### Tiền đề
- .NET 9.0 SDK
- SQL Server (LocalDB hoặc Server thực)
- Visual Studio 2022 hoặc JetBrains Rider / VS Code

### Các bước thực hiện

1. **Clone dự án:**
   ```bash
   git clone <url-repository>
   cd ProductManagement
   ```

2. **Cấu hình biến môi trường:**
   Tạo file `.env` tại thư mục gốc và thêm các khóa API của bạn:
   ```env
   SecretKey=your_stripe_secret_key_here
   PublishableKey=your_stripe_publishable_key_here
   ```

3. **Cấu hình Database:**
   Mở [appsettings.json](file:///d:/Hoc_Tap/Do_an_mon_hoc/ProductManagement/appsettings.json) và cập nhật chuỗi kết nối `DefaultConnection` phù hợp với máy của bạn.

4. **Cập nhật Database:**
   Mở Package Manager Console hoặc Terminal và chạy:
   ```bash
   dotnet ef database update
   ```

5. **Chạy ứng dụng:**
   ```bash
   dotnet run
   ```
   Ứng dụng sẽ tự động khởi tạo dữ liệu mẫu (Seed Data) bao gồm các tài khoản Admin, Manager và Customer trong lần chạy đầu tiên.

## 🔐 Tài khoản mặc định (Seed Data)
*(Sau khi chạy dự án, bạn có thể đăng nhập bằng các tài khoản mẫu được định nghĩa trong SeedData.cs)*
- **Admin**: admin@gmail.com / Admin123!
- **Manager**: manager@gmail.com / Manager123!
- **Customer**: customer@gmail.com / Customer123!
