## Thêm sslcert cho hệ thống
Ở phía server, cần khai báo chứng chỉ ssl cho cổng cung cấp dịch vụ api hay web service:

> Với Ip port là địa chỉ của server và port cung cấp dịch vụ\
Với certhash: lấy thumprint tại cert vừa cài ở bước 16 bằng cách:\
→ Double click vào 'ssc file name'.crt (huy.td1SC.crt)\
→ Vào mục detail: tìm đến dòng Thumbprint \

> Với appid: Tại visual studio\
→ chọn Tool \
→ Create GUID\
→ Chọn GUID format 4 ( Registry Format)\
→ Copy phần result 

******Vì ở đây, server được triển khai bằng C# chứ không phải bằng các app Hosting có sẵn như Nginx, Apache, Xampp, ...
Nên bước này rất quan trọng , nếu như server được triển khai bằng các app Hosting có sẵn thì bỏ qua bước này nhưng cần config tùy theo các app hosting đó.******


Mở CMD với quyền Admin, nhập lệnh: 
#### `netsh http add sslcert ipport='remote address' certhash='cert thumprint' appid='app id'`

## Trong code cần khai báo thêm end point đến dịch vụ https cho ip port vừa đk trên bước 
`public const string ENDPOINT = "https//:107.132.32.123";`\
`var listener = new HttpListener();`\
`listener.Prefixes.Add(ENDPOINT);`