# Explorer by DevToan

**Trình quản lý file cho Windows 11: nhẹ, đẹp, một file duy nhất 0,5 MB.**

Viết bằng Rust, vẽ thẳng bằng Win32, không kèm trình duyệt hay framework nào. Mở `C:\Windows\System32` với hơn 5.000 mục chỉ tốn khoảng **11 MB RAM**.

### [⬇ Tải về explorer-by-devtoan.exe](https://github.com/Dev-Toan/explorerRust-by-Devtoan2k4/raw/main/explorer-by-devtoan.exe)

Không cần cài đặt, không cần quyền quản trị. Tải về, bấm đúp là dùng.

![Tìm kiếm ngay khi gõ, trên nền kính mờ](images/tim-kiem.png)

## Có gì hay

- **Nền kính mờ** của Windows 11, bo góc mềm, tự theo chế độ sáng / tối.
- **Nhiều tab** trong một cửa sổ. Bấm chuột giữa vào thư mục để mở tab mới.
- **Tìm kiếm tức thì**, hiểu tiếng Việt: gõ `tai lieu` là ra `Tài liệu`. Nhấn `Enter` để tìm cả trong thư mục con.
- **Khung chi tiết**: xem trước ảnh, kích thước, ngày tạo, vị trí mà không cần mở file.
- **Menu chuột phải quen thuộc** của Windows, gồm cả mục của các phần mềm bạn đã cài.
- **Thanh bên đầy đủ**: Desktop, Downloads, Pictures, This PC, Network, Linux.
- **Sao chép, kéo thả, xóa vào Thùng rác** hoạt động chung với Explorer của Windows.
- **Tự cập nhật** khi file thay đổi, vẫn giữ mục đang chọn và vị trí cuộn.

![Khung chi tiết với ảnh xem trước](images/chi-tiet.png)

## Bắt đầu

1. [Tải file exe](https://github.com/Dev-Toan/explorerRust-by-Devtoan2k4/raw/main/explorer-by-devtoan.exe) và đặt vào một thư mục cố định.
2. Bấm đúp để mở.

Ứng dụng chưa có chữ ký số nên Windows có thể hiện "Windows protected your PC". Nếu bạn tin tưởng file này, bấm **More info → Run anyway**.

## Mở mọi thư mục bằng ứng dụng này

Mở PowerShell tại thư mục chứa file exe rồi chạy:

```powershell
.\explorer-by-devtoan.exe --register
```

Muốn trở lại như cũ:

```powershell
.\explorer-by-devtoan.exe --unregister
```

Hãy chạy `--unregister` **trước khi** xóa hoặc chuyển file exe. Trên một số bản Windows 11, phím `Win+E` vẫn mở Explorer gốc.

## Phím tắt

| Phím | Tác dụng |
| --- | --- |
| `Alt+←` / `Alt+→` / `Alt+↑` | Quay lại / tiến tới / lên thư mục cha |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Sao chép / cắt / dán |
| `Ctrl+Shift+N` | Thư mục mới |
| `F2` | Đổi tên |
| `Delete` | Xóa vào Thùng rác |
| `F5` | Làm mới |
| `Alt+Shift+P` | Bật / tắt khung chi tiết |

## Yêu cầu

- Windows 11, 64-bit (x64). Chưa thử trên Windows 10.
- Đây là ứng dụng quản lý file độc lập, không thay thế taskbar, desktop hay menu Start.

## Kiểm tra file tải về

SHA-256 của `explorer-by-devtoan.exe`:

```
66706bbdeb2d0814d16d9ebf58485b962cd33daf3c7bebff0ee1d09cd799c6b3
```

---

© 2026 DevToan. Phần mềm được phát hành dưới dạng file chạy, không kèm mã nguồn.
