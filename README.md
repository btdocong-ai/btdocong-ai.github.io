# Két Mật Khẩu — bản web

Trình quản lý mật khẩu cá nhân chạy hoàn toàn trong trình duyệt.

- Mã hoá AES‑256‑GCM, khoá sinh từ mật khẩu chính bằng PBKDF2‑SHA256 (600.000 vòng), dùng Web Crypto.
- Dữ liệu chỉ nằm trong trình duyệt của người dùng; repo này chỉ chứa mã giao diện, không chứa dữ liệu hay mật khẩu nào.
- Tuỳ chọn đồng bộ qua Google Drive (thư mục ẩn `appDataFolder`); chỉ bản đã mã hoá được tải lên.
