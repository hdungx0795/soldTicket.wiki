****# Tạo MyWeb sử dụng Laravel Framework

```
composer create-project --prefer-dist laravel/laravel MyWeb

```
<img width="304" height="892" alt="image" src="https://github.com/user-attachments/assets/a88606d9-a321-4d70-9861-926fbb741b7d" />


# Tìm hiểu myWEb

## Comment

1 dòng comment //

```
/**
     * The attributes that are mass assignable.
     * block comment
     * @var list<string>
     */

```

# Khai báo class trong php

```
<?php

namespace App\Http\Controllers;

abstract class Controller
{
    //
}
```
# MVC

```
class DaiController extends Controller
{
    public function index(){

        $name = 'dai..................';
        echo $name;


    return view('DaiView');
    }
    
}

```