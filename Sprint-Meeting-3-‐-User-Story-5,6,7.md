# Product Backlog  

## User Story 5: Route  
🔹 Route là nơi định nghĩa "đường đi" khi người dùng gõ URL → Laravel sẽ biết phải gọi **Controller** nào, hoặc trả về **View** nào.  

**Ví dụ:**  
- File định nghĩa: `routes/web.php` (cho web) hoặc `routes/api.php` (cho API).  
- Khi bạn vào một đường link trên trình duyệt, request sẽ chạy qua **Router** trước.  

`Route::get('Product','App\HTTP\Controller\ProductController@displayProduct' );`

## User Story 6: Controller

🔹 Controller giống như "người quản lý logic". Nó nhận dữ liệu từ Router, xử lý, rồi quyết định trả về View hoặc dữ liệu JSON.

**Ví dụ:**

- Controllers thường nằm ở: app/Http/Controllers/

- Dùng lệnh tạo Controller:  

* php artisan make:Controller ProductController  

``` <?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class ProductController extends Controller
{
     public function index(){
        $name = 'Product';
        echo $name;
    return view('Product View');
    }
}
```
👉 Controller này nhận ID từ URL, tìm User trong database, rồi gửi dữ liệu đó cho View user.profile.

## User Story 7: View

🔹 View là nơi hiển thị dữ liệu cho người dùng. Trong Laravel, View thường viết bằng Blade template.

**Ví dụ:**

- Views được lưu ở: resources/views/

- Blade hỗ trợ cú pháp ngắn gọn ({{ }}, @if, @foreach, …)

``` <!DOCTYPE html>
<html>
<head>
    <title> Web tạo Web</title>
</head>
<body>
    <h1>Các bản Web demo</h1>
    <p></p>
</body>
</html> 
```
