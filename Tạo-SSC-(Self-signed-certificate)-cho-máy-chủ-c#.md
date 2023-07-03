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

> > Trong 1 số trường hợp cài CA, cần file crt như trên thiết bị IOS\ 
> > Có thể convert pem -> crt bằng lệnh openssl hoặc đuôi pem -> crt trực tiếp\
> > [Hướng dẫn cài CA trên IOS](https://support.hcltechsw.com/csm?id=kb_article&sysparm_article=KB0028833)

***

> ### 3.3.Tạo pfx để install CA đến Store 
> > (Có thể import trực tiếp pem tới store bằng MMC và bỏ qua bước 6 - 8)\
> > Convert pfx với private key đính kèm:\
> > `winpty openssl pkcs12 -inkey <key file name>.key -export -in <pem file name>.pem -out <pfx file name>.pfx`\
> > **ví dụ**:\
> > `winpty openssl pkcs12 -inkey huy.td1CA.key -export -in huy.td1CA.pem -out huy.td1CA.pfx`

> > Convert pfx không đính kèm private key:\
> > `winpty openssl pkcs12 -export  -nokeys -in <pem file name>.pem -out <pfx file name>.pfx`
***

## 4.Cài đặt CA
> > 4.1.Double click file pfx vừa tạo tại 3.3, chọn Local Machine, rồi Next, Next\
> > 4.2.Nhập password tại bước 3.3 khi tạo file pfx, rồi Next\
> > 4.3.Chọn "Place all certificate in the following store" → Browse → Trusted root Certification Authorities → Next\

## 5.Khởi tạo SSC
> ### 5.1.Khởi tạo public key cho SSC
> > `winpty openssl genrsa -out <public key file name>.key 2048`
> > **ví dụ**: \
> > `winpty openssl genrsa -out huy.td1SC.key 2048`
> ### 5.2.Tạo csr từ public key
> > `winpty openssl req -new -key <public key file name>.key -out <csr file name>.csr -keyout <csr file name>.csr`
> > **ví dụ**: \
> > `winpty openssl req -new -key huy.td1SC.key -out huy.td1SC.csr -keyout huy.td1SC.csr`
> ### 5.3.Tạo file config.ext dùng trong quá trình cấp chữ ký từ CA sang CSR
> > Nếu server của bạn sử dụng địa chỉ ip cho việc truy cập hay nói cách khác là bạn không có domain
> > > authorityKeyIdentifier=keyid,issuer\
basicConstraints=CA:FALSE\
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment\
subjectAltName = @alt_names\
\
[alt_names]\
IP.1 = 'IP server'\
\
**Ví dụ**:\
authorityKeyIdentifier=keyid,issuer\
basicConstraints=CA:FALSE\
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment\
subjectAltName = @alt_names\
\
[alt_names]\
IP.1 = 107.127.131.89

> > > ***
> > Nếu server của bạn sử dụng domain cho việc truy cập
> > > authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE\
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment\
subjectAltName = @alt_names\
\
[alt_names]\
DNS.1 = 'domain name'\
\
**Ví dụ**:\
authorityKeyIdentifier=keyid,issuer\
basicConstraints=CA:FALSE\
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment\
subjectAltName = @alt_names\
\
[alt_names]\
DNS.1 = *.google.com

> >**Lưu ý: việc đặt ip hay domain name rất quan trọng, nếu bạn không làm đúng có thể xảy ra lỗi khi truy cập từ browser NET::ERR_CERT_COMMON_NAME_INVALID**
> ### 5.4.Cấp phát chứng chỉ từ CA
> > `winpty openssl x509 -req -in huy.td1SC.csr -CA <pem file name>.pem -CAkey <private key file name>.key -CAcreateserial -out <ssc file name>.crt -days 825 -sha256 -extfile <ext file name>.ext`\
> > **Ví dụ**:\
> > `winpty openssl x509 -req -in huy.td1SC.csr -CA huy.td1CA.pem -CAkey huy.td1CA.key -CAcreateserial -out huy.td1SC.crt -days 825 -sha256 -extfile config.ext`

> ### 5.5.Tạo file pfx để cài đặt SSC cho server
> > `winpty openssl pkcs12 -inkey <public key file name>.key -in <ssc file name>.crt -export -out <pfx cho ssc file name>.pfx`\
**Ví dụ**:\
`winpty openssl pkcs12 -inkey huy.td1SC.key -in huy.td1SC.crt -export -out huy.td1SC.pfx`

## 6.Cài đặt SSC
> > 6.1.Double click file pfx vừa tạo tại 5.5, chọn Local Machine, rồi Next, Next\
> > 6.2.Nhập password và chọn "Mark this key as exportable..." rồi Next\
> > 6.3.Chọn "Place all certificate in the following store" → Browse → Personal → Next