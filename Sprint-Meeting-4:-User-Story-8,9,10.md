## User Story 8: Database;   
### Định nghĩa:  
* Trong Laravel, Database là nơi lưu trữ dữ liệu của ứng dụng. Laravel hỗ trợ nhiều hệ quản trị CSDL: MySQL, PostgreSQL, SQLite, SQL Server…  
* Laravel cung cấp API đơn giản để kết nối, truy vấn dữ liệu thông qua Query Builder hoặc Eloquent ORM.  
### Dùng để làm gì:
* Lưu thông tin người dùng, sản phẩm, bài viết…

* Truy xuất, cập nhật, xóa dữ liệu một cách có tổ chức.
#### Ví Dụ: File cấu hình kết nối CSDL:`config/database.php`  
```php
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=root
DB_PASSWORD=

```
### Model
* Model trong Laravel là lớp (class) đại diện cho một bảng trong database.  

* Nó cho phép bạn thao tác dữ liệu (CRUD: Create, Read, Update, Delete) bằng Eloquent ORM thay vì viết SQL trực tiếp.
<img width="786" height="221" alt="image" src="https://github.com/user-attachments/assets/873f5c26-ed6d-495d-8f13-d28edfd27443" />

  
## User Story 9:Migration;  
### Định nghĩa:  
* Migration là “version control” cho cơ sở dữ liệu trong Laravel.

* Nó cho phép định nghĩa cấu trúc bảng (schema) bằng code PHP thay vì viết SQL thủ công.  
### Dùng để làm gì:   
* Tạo, sửa đổi, xóa bảng hoặc cột dễ dàng.

* Giúp đồng bộ database giữa nhiều môi trường (dev, test, production).  
#### Ví dụ: Tạo migration cho bảng `users`

`php artisan make:migration create_users_table` 
 
#### File migration `(database/migrations/..._create_users_table.php)`:  
```php
public function up(): void {
    Schema::create('users', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('email')->unique();
        $table->timestamps();
    });
}

public function down(): void {
    Schema::dropIfExists('users');
}
```  
**! Cách chạy migration **:  
`php artisan migrate `
## User Story 10:Eloquent ORM;  
### Định nghĩa:  
* Eloquent ORM là Object Relational Mapper của Laravel.

* Nó cho phép làm việc với database bằng model (class PHP) thay vì query SQL thuần.  
### Dùng để làm gì:  
 * Đại diện cho mỗi bảng là một Model.

* Cung cấp cú pháp rõ ràng để thao tác CRUD (Create, Read, Update, Delete).

* Hỗ trợ quan hệ (One-to-One, One-to-Many, Many-to-Many…).  
#### Ví dụ: Model `User` đại diện cho bảng `users`  
 ```php
use App\Models\User;

// Lấy tất cả user
$users = User::all();

// Tạo user mới
$user = new User();
$user->name = "Alice";
$user->email = "alice@example.com";
$user->save();

// Tìm user theo id
$user = User::find(1);
```  





 

