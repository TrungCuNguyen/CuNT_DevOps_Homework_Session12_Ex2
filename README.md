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

---

# Bài tập 2: Cấu hình Timeout cho Nginx (tránh lỗi 504 Gateway Time-out)

## 1. Tình huống & Nguyên nhân

- Ứng dụng Spring Boot xử lý API `/api/export/` mất khoảng **90 giây**.
- Nginx mặc định có giá trị timeout cho proxy là **60 giây**, nên khi backend chưa kịp trả dữ liệu sau 60 giây, Nginx sẽ ngắt kết nối và trả về lỗi `504 Gateway Time-out`.

---

## 2. File cấu hình Nginx sau khi cập nhật ([api-export.conf](./api-export.conf))

```nginx
server {
    listen 80;
    server_name api.example.com;

    location /api/export/ {
        proxy_pass http://localhost:8080;
        proxy_connect_timeout 120s;
        proxy_send_timeout 120s;
        proxy_read_timeout 120s;
    }
}
```

---

## 3. Giải thích ý nghĩa các thông số timeout

- **`proxy_connect_timeout 120s;`**: Thời gian tối đa Nginx chờ để thiết lập kết nối tới server backend (Spring Boot). Mặc định là `60s`.
- **`proxy_send_timeout 120s;`**: Thời gian tối đa giữa hai thao tác ghi liên tiếp khi Nginx gửi dữ liệu request lên backend. Nếu backend không nhận dữ liệu trong khoảng thời gian này, kết nối sẽ bị đóng. Mặc định là `60s`.
- **`proxy_read_timeout 120s;`**: Thời gian tối đa giữa hai thao tác đọc liên tiếp khi Nginx chờ phản hồi từ backend. Đây là thông số quan trọng nhất trong tình huống này: vì quá trình export báo cáo tốn ~90 giây, việc tăng lên `120s` giúp Nginx đủ thời gian chờ Spring Boot xử lý xong và trả dữ liệu về, tránh lỗi `504 Gateway Time-out`.

---

## 4. Kiểm tra và áp dụng cấu hình

```bash
sudo nginx -t
sudo systemctl reload nginx
```
