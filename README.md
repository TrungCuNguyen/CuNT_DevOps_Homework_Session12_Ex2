# Bài tập: Phân tích thông báo lỗi và sửa lỗi syntax cấu hình Nginx

## 1. Xác định nguyên nhân lỗi

Thông báo lỗi từ Nginx:
```text
nginx: [emerg] unexpected "proxy_set_header" in /etc/nginx/sites-enabled/app.conf:7
```

**Nguyên nhân:**
- Tại **dòng 6** trong file `/etc/nginx/sites-enabled/app.conf`, chỉ thị `proxy_pass http://localhost:8080` bị **thiếu dấu chấm phẩy (`;`)** ở cuối dòng.
- Trong cú pháp cấu hình Nginx, mỗi chỉ thị (directive) phải kết thúc bằng dấu `;`. Vì dòng 6 thiếu `;`, Nginx không biết câu lệnh đã kết thúc nên khi đọc đến dòng 7 (`proxy_set_header`), trình phân tích cú pháp báo lỗi `unexpected "proxy_set_header"`.

---

## 2. Sửa lỗi cấu hình (`app.conf`)

### Dòng bị lỗi (dòng 6)
```nginx
        proxy_pass http://localhost:8080
```

### Cách sửa
Thêm dấu `;` vào cuối dòng 6:
```nginx
        proxy_pass http://localhost:8080;
```

### File cấu hình hoàn chỉnh ([app.conf](./app.conf))
```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## 3. Lệnh kiểm tra cấu hình và khởi động lại / reload Nginx

1. **Kiểm tra cú pháp cấu hình Nginx:**
```bash
sudo nginx -t
```
Nếu cấu hình hợp lệ, kết quả trả về sẽ là:
```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

2. **Tải lại cấu hình (reload) mà không làm gián đoạn kết nối hiện tại:**
```bash
sudo systemctl reload nginx
```
*(Hoặc dùng lệnh trực tiếp của Nginx: `sudo nginx -s reload`)*

3. **Khởi động lại (restart) dịch vụ Nginx (nếu dịch vụ đang dừng hoặc cần khởi động lại hoàn toàn):**
```bash
sudo systemctl restart nginx
```

4. **Kiểm tra trạng thái dịch vụ Nginx:**
```bash
sudo systemctl status nginx
```
