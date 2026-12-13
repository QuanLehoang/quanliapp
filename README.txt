# THCSKL — bộ chạy Windows

Trong thư mục này có `THCSKL.exe` cho máy người dùng và `sac-server.exe` cho một máy chủ tại trường.

## Cài máy chủ trường

Chép thư mục này vào máy Windows ở trường luôn bật. Mở PowerShell bằng **Run as administrator** tại thư mục vừa chép, rồi chạy:

```powershell
powershell -ExecutionPolicy Bypass -File .\install-server.ps1 -BinaryPath .\sac-server.exe
```

API sẽ tự chạy khi Windows khởi động lại. Database nằm ở `%ProgramData%\THCSKL\SchoolAppControl\data\sac.db`.

Trước khi client kết nối, máy chủ cần cấu hình HTTPS reverse proxy với tên máy chủ/chứng chỉ hợp lệ. API chỉ nghe trên `127.0.0.1:8787`; không mở trực tiếp cổng này ra mạng.

## Mở giao diện

Chạy `THCSKL.exe` trên từng máy người dùng. Nhập địa chỉ HTTPS của máy chủ vào ô **Địa chỉ API trung tâm**, bấm **Kiểm tra**, rồi đăng nhập.

Khi máy chủ mất điện hoặc tắt, giao diện tạm mất kết nối; database vẫn còn trên ổ đĩa và API tự khởi động lại khi Windows chạy lên. Đây là bản EXE chạy trực tiếp; bộ cài MSI/NSIS riêng chưa được tạo.
