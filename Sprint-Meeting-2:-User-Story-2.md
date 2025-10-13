# Tạo MyWeb sử dụng Laravel Framework

```
composer create-project --prefer-dist laravel/laravel MyWeb

```

![alt](https://github.com/buivandai05/MyWeb/blob/main/acsset/image/myWeb.png)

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