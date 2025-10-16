# User Story 14: Phát triển Result API trong Laravel  

# Result API — Laravel  
## Tổng quan (What is it?)  
#### Result API là một RESTful API trong Laravel để quản lý kết quả (ví dụ: điểm thi, kết quả bài kiểm tra, hoặc điểm đánh giá). API này cung cấp các thao tác CRUD (Create, Read, Update, Delete), hỗ trợ phân trang, lọc, sắp xếp và trả về dữ liệu qua JSON Resource để dễ dùng cho frontend (React/Vue) hoặc mobile app.

** Mục tiêu **
* Lưu trữ kết quả cho từng user.  
* Dễ mở rộng (thêm trường meta dạng JSON để lưu dữ liệu tùy biến).  
*  Bảo mật bằng sanctum (hoặc passport), có thể áp dụng middleware/authorization. 

Miêu tả (What is it ?) 
+ Code 
+ Demo (Screenshot) 

# User Story 15 :APT Controller  
## 📝 Miêu tả (What is it ?)

#### APT Controller là thành phần chịu trách nhiệm xử lý các yêu cầu liên quan đến dữ liệu sân bay (Airport) trong hệ thống.
Nó đảm nhận vai trò kết nối giữa tầng giao diện (Frontend) và tầng dịch vụ (Service/Model), đảm bảo dữ liệu được lấy, thêm, sửa, xóa đúng quy trình.  
** Chức năng **  
* Lấy danh sách tất cả các sân bay.

* Thêm mới thông tin sân bay.

* Cập nhật thông tin sân bay.

* Xóa sân bay theo mã định danh.

* Trả về dữ liệu dưới dạng JSON cho client.  


+ code
Demo (Screenshot) 