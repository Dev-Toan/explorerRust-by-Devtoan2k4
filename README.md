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

## Tải và mở lần đầu

1. [Tải file exe](https://github.com/Dev-Toan/explorerRust-by-Devtoan2k4/raw/main/explorer-by-devtoan.exe).
2. Chuyển file vào một thư mục cố định, ví dụ `D:\Apps\Explorer by DevToan`. Đừng để trong Downloads vì dễ xóa nhầm.
3. Bấm đúp để mở.
4. Nếu Windows hiện "Windows protected your PC", đó là vì ứng dụng chưa có chữ ký số. Nếu bạn tin tưởng file này, bấm **More info → Run anyway**. Muốn chắc chắn hơn, xem [Kiểm tra file tải về](#kiểm-tra-file-tải-về).
5. Để mở nhanh lần sau: khi ứng dụng đang chạy, bấm chuột phải vào icon của nó trên taskbar rồi chọn **Pin to taskbar**.

## Cách dùng

**Đi lại giữa các thư mục.** Bấm đúp để mở. Các nút ở góc trái trên là quay lại, tiến tới, lên thư mục cha và làm mới. Có thể gõ thẳng đường dẫn vào ô địa chỉ rồi nhấn `Enter`, kể cả dạng `%TEMP%`.

**Sao chép, đổi tên, xóa.** Bấm chuột phải vào file để mở menu, hoặc dùng [phím tắt](#phím-tắt). Kéo thả file cũng được.

**Dùng nhiều tab.** Bấm `+` hoặc `Ctrl+T` để thêm tab, bấm chuột giữa vào thư mục để mở nó trong tab mới, `Ctrl+W` để đóng.

**Tìm file.** Bấm ô tìm kiếm hoặc `Ctrl+F` rồi gõ:

| Gõ | Kết quả |
| --- | --- |
| `tai lieu` | Tên có chứa "tài liệu", không cần gõ dấu |
| `*.pdf` | Mọi file PDF |

Khi gõ, danh sách lọc ngay trong thư mục đang mở. Nhấn `Enter` để tìm cả trong thư mục con, `Esc` để bỏ tìm.

**Xem chi tiết file.** Bấm nút **Chi tiết** ở góc phải trên, rồi chọn một file. Ứng dụng nhớ lựa chọn này cho lần mở sau. Cửa sổ quá hẹp thì khung tự ẩn, hãy kéo rộng ra.

**Sắp xếp.** Bấm vào tiêu đề cột Tên, Ngày sửa đổi hoặc Kích thước. Bấm lần nữa để đảo thứ tự.

## Mở mọi thư mục bằng ứng dụng này

Bước này không bắt buộc. Làm xong, bấm đúp thư mục ở bất cứ đâu, kể cả ngoài desktop, sẽ mở bằng ứng dụng này.

Trong thư mục chứa file exe, bấm chuột phải vào chỗ trống, chọn **Open in Terminal**, rồi chạy:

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
| `Enter` | Mở thư mục hoặc file đang chọn |
| `Alt+←` hoặc `Backspace` | Quay lại |
| `Alt+→` / `Alt+↑` | Tiến tới / lên thư mục cha |
| `Ctrl+L` | Vào ô địa chỉ |
| `Ctrl+F` | Vào ô tìm kiếm |
| `Ctrl+T` / `Ctrl+W` | Mở / đóng tab |
| `Ctrl+Tab` | Sang tab kế tiếp |
| `Ctrl+A` | Chọn tất cả |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Sao chép / cắt / dán |
| `Ctrl+Shift+N` | Thư mục mới |
| `F2` | Đổi tên |
| `Delete` | Xóa vào Thùng rác |
| `Shift+Delete` | Xóa hẳn, không vào Thùng rác |
| `F5` | Làm mới |
| `Alt+Shift+P` | Bật / tắt khung chi tiết |

## Cập nhật và gỡ bỏ

**Cập nhật:** đóng hết cửa sổ của ứng dụng, tải file mới rồi chép đè lên file cũ ở đúng chỗ cũ.

**Gỡ bỏ:** nếu đã chạy `--register` thì chạy `--unregister` trước, sau đó xóa file exe.

## Yêu cầu

- Windows 11, 64-bit (x64). Chưa thử trên Windows 10.
- Đây là ứng dụng quản lý file độc lập, không thay thế taskbar, desktop hay menu Start.

## Kiểm tra file tải về

Bước này không bắt buộc, dùng để chắc chắn file bạn nhận đúng là file đăng ở đây, không hỏng và không bị ai sửa. Nên làm nếu bạn lấy file từ nơi khác.

Mở Terminal tại thư mục chứa file rồi chạy:

```powershell
Get-FileHash .\explorer-by-devtoan.exe
```

Dãy ở cột **Hash** phải trùng với dãy dưới đây (chữ hoa hay thường đều được):

```
66706bbdeb2d0814d16d9ebf58485b962cd33daf3c7bebff0ee1d09cd799c6b3
```

Nếu khác, hãy xóa file đó và tải lại từ trang này.

## Liên hệ và góp ý

- **Zalo:** [0773332973](https://zalo.me/0773332973)
- **Mọi góp ý, báo lỗi xin gửi về:** [gamehub.devtoan.workers.dev](https://gamehub.devtoan.workers.dev/)

Cách gửi góp ý trên trang này:

1. Kéo xuống cuối trang, bấm **BÁO LỖI**.
2. Để nguyên mục "Toàn bộ cổng game DevToanGameHub (lỗi chung)".
3. Ở ô tiêu đề, ghi `Explorer` ở đầu, ví dụ: `Explorer: không mở được ổ D`.
4. Mô tả bạn đã làm gì và thấy gì, đính kèm ảnh chụp màn hình nếu có, rồi gửi.

Góp ý sẽ được chuyển thẳng tới DevToan.

---

© 2026 DevToan. Phần mềm được phát hành dưới dạng file chạy, không kèm mã nguồn.
