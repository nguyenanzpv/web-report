# Web report Specification

## 1. User

### Tổng quan

-   Xây dựng web app bằng ngôn ngữ python dash hoặc nodejs
-   Phát triển thêm dashboard native bằng dataease cho phép user kết nối các database, data warehouse để kéo thả dashboard. 
- 	Cần việt hóa lại ngôn ngữ anh việt cho dataease. 
- 	Cần customize và phát triển thêm về quản lý phân quyền theo nhóm cho dataease
-   Cần customize và cho phép login qua SSO/ Azure AD
-   Cần customerize cho phép embeded power bi service vào dataease.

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
    -   Số lần xem/tải dashboard/report theo từng nhóm/phòng ban, theo từng user
-   Phân quyền:
    -   User chỉ thấy được báo cáo/ dữ liệu theo phân quyền cho nhóm hoặc user

#### c. Xem Dashboard/Report

-   Truy cập dashboard/report theo quyền

-   Đối với tab Report. Cho phép filter theo nhiều chiều:
    -   Thời gian: ngày, tháng, năm, loại báo cáo, đơn vị
    -   Chọn 1 report -> user có thể chọn các field cần hiển thị -> nhập thêm các điệu kiện lọc -> hệ thống trả giao báo cáo ở giao diện web. Cho phép xuất dữ liệu thành excel, csv
	
-	Đối với dashboard embeded:
	- USer chọn dashboard để xem. Filter chiếu và xem báo cáo. 

- Đối với phần tạo dashboard kéo thả của dataease:
	- User có thể chọn kết nối đến database, excel và tạo dashboard bằng kéo thả. 


#### d. Xuất báo cáo

-   Export dữ liệu ra Excel
-   Mask dữ liệu nhạy cảm theo config


------------------------------------------------------------------------

### B. Admin Features

#### a. Phân quyền

-   Quản lý quyền truy cập:
    -   Dashboard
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
	


## 2. Hạ tầng & Database

-   Backend: python, nodejs
-	Frontend: react
-   Database: PostgreSQL để lưu trữ account local, logs....
-   Kết nối đến oracle data warehouse hay microsoft fabric, hay 1 db cloud khác để lấy data.
-	Triển khai ảo hóa với docker
- 	CI/CD với github
- 	Đảm bão performance cho 200-300 user cùng lúc.
- 	Cache dữ liệu report để xuất nhanh nhất.
