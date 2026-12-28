# Bài 2: Định tuyến Request đến API Gateway

## 1. File cấu hình Nginx (`/etc/nginx/sites-available/default`)

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name domain.com www.domain.com;

    # Định tuyến API Gateway
    location /api/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Định tuyến Frontend (/, /about, /products, ...)
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

## 2. Giải thích định tuyến & các Header quan trọng

* **Path-based routing:** Prefix dài hơn (`/api/`) được ưu tiên hơn `/`, nên request dạng `/api/...` đi tới `127.0.0.1:8080`, còn `/`, `/about`, `/products` đi tới `127.0.0.1:3000`.
* **`proxy_pass http://127.0.0.1:8080;`:** Giữ nguyên tiền tố `/api/` khi chuyển tiếp tới API Gateway.
* **`Host $host;`:** Giữ tên miền gốc của request.
* **`X-Real-IP $remote_addr;`:** Gửi IP client trực tiếp trước Nginx.
* **`X-Forwarded-For $proxy_add_x_forwarded_for;`:** Nối chuỗi IP đi qua proxy/CDN.
* **`X-Forwarded-Proto $scheme;`:** Cho Backend biết giao thức gốc (`http`/`https`).

## 3. Câu hỏi bẫy: Tại sao phải truyền `X-Forwarded-For`? Không truyền thì Backend thấy IP của ai?

* Nếu không truyền `X-Forwarded-For`, Backend API Gateway sẽ chỉ nhìn thấy **IP của Nginx (thường là `127.0.0.1` hoặc IP nội bộ của Nginx)**.
* **Tác hại thực tế:**
  * Sai rate limiting / chống DDoS (mọi user bị gộp chung 1 IP).
  * Mất dấu vết IP thật trong audit log, điều tra gian lận hoặc geo-blocking.
  * Lưu ý bảo mật: Backend chỉ nên tin cậy `X-Forwarded-For` khi đã cấu hình `trusted_proxies` cho Nginx.

## 4. Kiểm tra thực tế

```bash
sudo nginx -t
sudo systemctl reload nginx

curl -i http://localhost/products
curl -i http://localhost/api/health
```