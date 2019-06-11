
# 第一次上传修改的文件
1. 修改composer.json内容，增加插件：
```
"aliyuncs/oss-sdk-php": "^2.3",//阿里云
"barryvdh/laravel-cors": "^0.11.0",//跨域
"guzzlehttp/guzzle": "^6.3",//请求
"intervention/image": "^2.3",//图片编辑
"maatwebsite/excel": "~2.1.0",//excel
"overtrue/laravel-wechat": "~4.0",//微信
"predis/predis": "^1.1",
"simplesoftwareio/simple-qrcode": "^2.0",//二维码
"spatie/laravel-permission": "^2.12",//权限
"toplan/laravel-sms": "~2.6",//短信
"tymon/jwt-auth": "^1.0.0-rc.2"//登陆
```

2.routes文件中新增：admin.php  front.php

3.config文件夹修改配置：
```
//修改部分
app.php 
auth.php
//新增部分
cors.php
excel.php
jwt.php
laravel-sms.php
others.php
permission.php
phpsms.php
wechat.php
image.php
``` 

4.app/Providers修改: RouteServiceProvider.php

5.新增app/Models文件夹,app/Models/Admin.php,app/Models/User.php

6.新增app/Libs文件夹，app/Libs/Alioss.php

7.新增app/Jobs文件夹

8.修改app/Http文件夹下：kernel.php

9.修改app/Http/Middleware文件夹下：
```
//修改的文件
VerifyCsrfToken.php
//新增的
PaginationMiddleware.php //文件用于分页
Admin//文件夹
Front//文件夹
```

10.修改app/Http/Controllers文件夹下：
```
//修改的文件
Controller.php
//新增的文件夹
Admin
Front
```

11.新增app/Helper,app/Helper/functions.php