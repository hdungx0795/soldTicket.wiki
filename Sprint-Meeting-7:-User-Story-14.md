# User Story 14: Phát triển Result API trong Laravel  

# Result API — Laravel  
## Tổng quan (What is it?)  
#### Result API là một RESTful API trong Laravel để quản lý kết quả (ví dụ: điểm thi, kết quả bài kiểm tra, hoặc điểm đánh giá). API này cung cấp các thao tác CRUD (Create, Read, Update, Delete), hỗ trợ phân trang, lọc, sắp xếp và trả về dữ liệu qua JSON Resource để dễ dùng cho frontend (React/Vue) hoặc mobile app.

** Mục tiêu **
* Lưu trữ kết quả cho từng user.  
* Dễ mở rộng (thêm trường meta dạng JSON để lưu dữ liệu tùy biến).  
*  Bảo mật bằng sanctum (hoặc passport), có thể áp dụng middleware/authorization. 

## Demo code 
<img width="1420" height="393" alt="image" src="https://github.com/user-attachments/assets/39d4b7bb-3976-4d55-92b2-c59449653b33" />


# User Story 15 :APT Controller  
## 📝 Miêu tả (What is it ?)

#### API Controller là một phiên bản "tinh gọn" của Controller thông thường. 
 Nó tập trung hoàn toàn vào việc xử lý logic nghiệp vụ và trả về dữ liệu thô (JSON), không quan tâm đến giao diện (View). 
 Nó đảm nhận vai trò kết nối giữa tầng giao diện (Frontend) và tầng dịch vụ (Service/Model), đảm bảo dữ liệu được lấy, thêm, sửa, xóa đúng quy trình.  
** Chức năng **  
* Lấy danh sách tất cả các sân bay.

* Thêm mới thông tin sân bay.

* Cập nhật thông tin sân bay.

* Xóa sân bay theo mã định danh.

* Trả về dữ liệu dưới dạng JSON cho client.  

## Demo code
<img width="956" height="744" alt="image" src="https://github.com/user-attachments/assets/81408d53-c30e-4968-bd8b-14a1f7cd5fbd" />


