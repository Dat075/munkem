# Deploy lên GitHub Pages

## Bước 1: Tạo repo trên GitHub

1. Vào https://github.com/new
2. Repository name: `munkem` (hoặc tên bất kỳ)
3. Chọn **Public** (bắt buộc để dùng GitHub Pages miễn phí)
4. **KHÔNG** tick "Add a README file"
5. Bấm **Create repository**

## Bước 2: Push code lên

Mở PowerShell tại `d:\DAT\tool\A` và chạy:

```powershell
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/Dat075/munkem.git
git push -u origin main
```

> Khi push, GitHub sẽ yêu cầu đăng nhập. Dùng **Personal Access Token** (không phải mật khẩu):
> - Vào https://github.com/settings/tokens → Generate new token (classic)
> - Chọn scope `repo` → Generate → copy token
> - Khi git hỏi password, dán token vào

## Bước 3: Bật GitHub Pages

1. Vào repo → **Settings** → **Pages**
2. **Source**: chọn `Deploy from a branch`
3. **Branch**: `main` / `/ (root)` → **Save**
4. Đợi 1-2 phút, GitHub sẽ báo "Your site is live at ..."

## Bước 4: Trỏ domain munkem.indevs.in

File `CNAME` đã có sẵn trong repo với nội dung `munkem.indevs.in`.

Tại trang quản lý DNS của domain (Namecheap/GoDaddy/Cloudflare), thêm bản ghi:

| Type | Host | Value | TTL |
|------|------|-------|-----|
| CNAME | `munkem` | `dat075.github.io` | Automatic |

> **Lưu ý:** Nếu domain `indevs.in` dùng Cloudflare, phải tắt proxy (đám mây xám) cho bản ghi CNAME này, nếu không GitHub Pages sẽ báo lỗi SSL.

## Bước 5: Bật HTTPS

1. Quay lại **Settings** → **Pages**
2. Đợi DNS propagate (5 phút - 24h)
3. Tick **Enforce HTTPS**

## Kiểm tra

- Truy cập `https://munkem.indevs.in`
- Nếu chưa được, đợi DNS lan truyền rồi thử lại
