## 1.Cài đặt Git với Git Bash
## 2.Tạo folder rỗng, tại folder rỗng đó, chuột phải chọn Git Bash Here 
## 3.Khởi tạo CA
> ### 3.1.Tạo key cho CA
>>`winpty openssl genrsa -des3 -out <key file name>.key 2048`\
>>**ví dụ**: \
>>`winpty openssl genrsa -des3 -out huy.td1CA.key 2048`

***

> ### 3.2.Tạo pem từ key CA
> > `winpty openssl req -x509 -new -nodes -key <key file name>.key -sha256 -days 1825 -out <pem file name>.pem`\
> > **ví dụ**: \
> > `winpty openssl req -x509 -new -nodes -key huy.td1CA.key -sha256 -days 1825 -out huy.td1CA.pem`

***

> ### 3.3.Tạo pfx để install CA đến Store 
> > (Có thể import trực tiếp pem tới store bằng MMC và bỏ qua bước 6 - 8)\
> > `winpty openssl pkcs12 -inkey <key file name>.key -export -in <pem file name>.pem -out <pfx file name>.pfx `
> > **ví dụ**: \
> > `winpty openssl pkcs12 -inkey huy.td1CA.key -export -in huy.td1CA.pem -out huy.td1CA.pfx`

***

## 4.Cài đặt CA
> > Double click file pfx vừa tạo tại 3.3, chọn Local Machine, rồi Next, Next
> > Nhập password tại bước 3.3 khi tạo file pfx, rồi Next
> > Chọn "Place all certificate in the following store" → Browse → Trusted root Certification Authorities → Next

## 5.Khởi tạo SSC
