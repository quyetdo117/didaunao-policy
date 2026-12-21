# Đi đâu nào — Legal Website

Static HTML site cho các trang pháp lý của ứng dụng **Đi đâu nào**, deploy bằng GitHub Pages.

## Cấu trúc

- `index.html` — Chính sách bảo mật & Quyền riêng tư
- `terms.html` — Điều khoản sử dụng
- `delete-account.html` — Hướng dẫn xóa tài khoản & dữ liệu
- `assets/logo.png` — Logo ứng dụng (dùng cho header, hero và favicon)

## Thông tin pháp lý

- Chủ thể vận hành: Đỗ Minh Quyết
- Email liên hệ: doquyetads@gmail.com

## Deploy GitHub Pages

```bash
git init
git add .
git commit -m "Add legal pages for Didaunao"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

Sau đó vào repo → **Settings → Pages** → Source chọn **Deploy from a branch** → Branch `main`, thư mục `/ (root)` → Save.

URL mặc định: `https://<username>.github.io/<repo>/`

Có thể gắn custom domain (ví dụ `link.didaunao.io.vn`) trong phần **Custom domain** của GitHub Pages.
"# didaunao-policy" 
