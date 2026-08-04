# Web report Specification

## 1. User

### Tổng quan

-   Xây dựng web app bằng ngôn ngữ python dash hoặc nodejs 
-   Cho phép login qua SSO Office 365 và đăng ký tài khoản mới.
-   Cần customerize cho phép embeded power bi service, và các web report khác.

------------------------------------------------------------------------

### A. User Feature

#### a. Authentication

-   Login bằng:
    -   Account nội bộ (tự tạo)
    -   Microsoft Entra ID (tổ chức)
-   Quên mật khẩu (Forgot password)

#### b. Thống kê sử dụng

-   Hiển thị:
    -   Login / Logout
    -   Số lần xem/tải report theo từng nhóm/phòng ban, theo từng user
-   Phân quyền:
    -   User chỉ thấy được báo cáo/ dữ liệu theo phân quyền cho nhóm hoặc user

#### c. Xem Report

-   Truy cập các report theo quyền

-   Đối với tab Report. Cho phép filter theo nhiều chiều. Các chiều được admin định nghĩa trong quản lý admin lưu vào database:
    -   Thời gian: ngày, tháng, năm, loại báo cáo, đơn vị
    -   Chọn 1 report(đã được cấu hình load từ database, table, view nào ở chức năng admin) -> user có thể chọn các field cần hiển thị từ dropdownlist(load từ view/table/database map với report) -> nhập thêm các điệu kiện lọc -> hệ thống trả giao báo cáo ở giao diện web. Cho phép xuất dữ liệu thành excel, csv
	
-	Đối với dashboard embeded từ power bi service:
	- User chọn dashboard để xem. Filter chiếu và xem báo cáo. 



#### d. Xuất báo cáo

-   Export dữ liệu ra Excel
-   Masking dữ liệu nhạy cảm theo config từ trang admin


------------------------------------------------------------------------

### B. Admin Features

#### a. Phân quyền

-   Quản lý quyền truy cập:
    -   Dashboard embeded
    -   Report
    -   Feature
-   Áp dụng Row-Level Security (RLS):
    -   User chỉ thấy dữ liệu đơn vị mình, theo cấu hình phần quyền

#### b. Thống kê hệ thống

-   Tracking:
    -   Login / Logout
    -   View Dashboard/report
    -   Download Excel
-   Phân tích usage theo user/report

#### c. Quản lý User

-   Chức năng:
    -   Register
    -   Active / Inactive
    -   Reset password
-   Gửi email:
    -   Register
    -   Reset password
	
#### d. Cấu hình embeded dashboard
	- Cho phép tạo 1 page động và nhúng dashboard từ power bi service theo dạng embeded vào web
	- Cho phép kết nối đến các hệ thống database khác như oracle, sql server, postgres và microsoft fabric sql, microsoft fabric file để đọc dữ liệu và gắn vào 1 mẫu report cho phép user chọn lọc để xuất dữ liệu

## 2. Hạ tầng & Database

-   Backend: python hoặc nodejs
-	Frontend: react
-   Database: PostgreSQL để lưu trữ account local, logs....
-   Kết nối đến oracle data warehouse hay microsoft fabric, hay 1 db cloud khác để lấy data.
-	Triển khai ảo hóa với docker
- 	CI/CD với github
- 	Đảm bão performance cho 200-300 user cùng lúc.
- 	Cache dữ liệu report để xuất nhanh nhất.
