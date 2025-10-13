# User Story 11:  
## 📌 Middleware

### Định nghĩa:
* Middleware trong Laravel là một lớp trung gian nằm giữa request (yêu cầu từ client) và response (kết quả trả về). Nó giống như “bộ lọc” để xử lý logic trước hoặc sau khi request đi vào ứng dụng.

### Dùng để làm gì:

* Kiểm tra quyền truy cập (chỉ cho phép user đã đăng nhập mới truy cập).

* Thêm header, token vào request/response.

* Ghi log request, đếm số lần truy cập.

### Ví dụ:
* Trong `app/Http/Middleware/Authenticate.php:`

```php
public function handle($request, Closure $next)
{
    if (!auth()->check()) {
        return redirect('login');
    }
    return $next($request);
}
```
# User Story 12:  

👉 Middleware này sẽ kiểm tra user có đăng nhập không. Nếu chưa thì chuyển hướng sang trang login.

## 📌 Authentication

### Định nghĩa:
* Authentication (xác thực) là quá trình xác minh danh tính người dùng (ví dụ: username + password). Laravel cung cấp sẵn hệ thống Auth để đăng nhập, đăng xuất, quản lý user.

### Dùng để làm gì:

* Đảm bảo chỉ người dùng hợp lệ mới được truy cập vào hệ thống.

* Bảo mật dữ liệu và phân quyền (admin, user thường).

### Ví dụ:
* Trong route:
```php
Route::get('/dashboard', function () {
    return view('dashboard');
})->middleware('auth');
```
# User Story 13:  

👉 Chỉ user đã login mới vào được /dashboard.

## 📌 Blade Template

### Định nghĩa:
* Blade là template engine (bộ công cụ tạo giao diện) tích hợp sẵn trong Laravel. Nó cho phép viết HTML kèm PHP dễ dàng và gọn gàng hơn.

### Dùng để làm gì:

* Tách biệt phần giao diện (View) với logic (Controller).

* Tái sử dụng layout (header, footer, sidebar).

* Viết code HTML nhanh hơn nhờ cú pháp ngắn gọn.

### Ví dụ:
`resources/views/layouts/app.blade.php`
```html
<!DOCTYPE html>
<html>
<head>
    <title>My App - @yield('title')</title>
</head>
<body>
    <div class="content">
        @yield('content')
    </div>
</body>
</html>
```

`resources/views/home.blade.php`
``php
@extends('layouts.app')

@section('title', 'Home Page')

@section('content')
    <h1>Welcome to Home Page</h1>
@endsection
```