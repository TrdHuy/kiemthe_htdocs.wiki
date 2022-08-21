### **1. Config debug dự án trên Visual studio code**
* **Cài đặt extension**: php with Xdebug 

![image](https://user-images.githubusercontent.com/32306489/185785857-d9c5d094-6a52-458e-b85a-f5c7c38eccc3.png)

* **Cài đặt Xampp**: 
Sau khi cài đặt và config xampp xong, truy cập localhost/dashboard/phpinfo để lấy thông tin phiên bản php

* **Cài đặt Xdebug**: https://xdebug.org/wizard
Từ thông tin phiên bản php của xampp, paste vào 
![image](https://user-images.githubusercontent.com/32306489/185785974-1100f4cd-ef20-49f1-8549-e8c55b341052.png)

Sau đó hệ thống sẽ đưa phiên bản Xdebug phù hợp

Nhơ lưu ý phiên bản Xdebug là 3.x.x hay 2.x.x

* **Sau khi down Xdebug**, làm theo hướng dẫn trên trang xdebug.org (Cop file về thư mục, config file php)
* **Config file php.ini**:
![image](https://user-images.githubusercontent.com/32306489/185786098-65407599-fd82-4e7d-b2a2-03102a3f4836.png)

Để ý phiên bản Xdebug để điền thông tin vào file php.ini
điền thêm cả đường dẫn đến file xdebug như guide trên trang xdebug.org nhé!

* **Sử dụng Xdebug**: Trong visual studio code, thêm file lauch.json cho dự án cần 
![image](https://user-images.githubusercontent.com/32306489/185786206-5c358742-fbb4-4680-9b46-3fe5afd61836.png)

Đoạn code để config cho php debug trong lauch.json:
![image](https://user-images.githubusercontent.com/32306489/185786260-f1f9a532-f86d-4383-9a32-54765572d236.png)

Tại tab Run and Debug, 
![image](https://user-images.githubusercontent.com/32306489/185786323-4c4357dc-65e7-4d1b-8dad-eea0cab1bbbf.png)

click Listen for Xdebug (tên dự án), rồi sau đó sử dụng bình thường như các trình debug khác