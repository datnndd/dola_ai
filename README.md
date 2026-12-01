# Seedance Auto

Seedance Auto là ứng dụng desktop Windows dùng PySide6 để tạo video trên Dola, quản lý hàng đợi và theo dõi từng tác vụ từ lúc nhập prompt đến khi lưu MP4. Có thể chạy trực tiếp trên giao diện hoặc nhận tác vụ từ Auto Web.

![Màn hình Seedance Auto với ô nhập prompt, hàng đợi và nhật ký từng tác vụ](docs/images/task-queue.png)

*Các ảnh dùng tài khoản và tác vụ mẫu trong giao diện Qt của ứng dụng.*

## Các chức năng đã triển khai

### Tạo video và theo dõi tác vụ

- Nhập một prompt, dán nhiều dòng để tạo nhiều tác vụ hoặc thêm ảnh tham chiếu cho từng tác vụ. Chọn model Seedance 2.0 hoặc 2.5, tỷ lệ khung hình và thời lượng.
- Chạy các tác vụ đã chọn hoặc cả hàng đợi. Bảng hiển thị tài khoản, proxy, trạng thái, tiến độ và nhật ký riêng của từng tác vụ.
- Với tùy chọn **30s · ghép 2 × 15s**, ứng dụng tạo hai đoạn trong cùng hội thoại rồi ghép bằng FFmpeg. Có thể mở hội thoại đã lưu và chọn **Lấy kết quả cũ** để tiếp tục lấy video bằng tài khoản đã tạo hội thoại.
- Lưu MP4 vào thư mục đầu ra, hỗ trợ nâng cấp lên 1080p và xuất slideshow từ ảnh cục bộ bằng FFmpeg. Nguồn video và khả năng tải phụ thuộc vào kết quả Dola trả về và cấu hình đã chọn.

### Quản lý tài khoản Dola

- Đăng nhập, kiểm tra phiên và chọn tài khoản **Dùng chạy**. Giao diện hỗ trợ nhập cookie Dola, Google và Facebook, gồm nhập nhiều dòng cho Facebook.
- Tách profile theo tài khoản. Hỗ trợ Chrome/Chromium và liên kết profile Hidemium qua UUID. Proxy có thể cấu hình theo tài khoản hoặc lấy từ nguồn đã chọn trong Cài đặt.
- Lọc tài khoản theo trạng thái, gồm phiên hợp lệ, cần đăng nhập lại, hết điểm và giới hạn Work. Cookie và thông tin xác thực lưu cục bộ được bảo vệ bằng Windows DPAPI.

![Quản lý tài khoản Dola với các bộ lọc trạng thái, tùy chọn proxy và Hidemium UUID](docs/images/accounts.png)

### Auto Web

Nút **Chạy Auto** nhận tác vụ từ API web, gửi heartbeat để giữ quyền xử lý và báo lại trạng thái cùng đường dẫn video. Cấu hình nằm tại **Cài đặt → Auto • Web** và cần API key cùng máy đã được quản trị viên duyệt.

Khi Dola báo hết lượt Work, hàng đợi giữ tác vụ và chuyển sang tài khoản còn lượt. Nếu các tài khoản phù hợp đều bị khóa Work, Auto chờ đến khi có tài khoản khả dụng trở lại. Với lỗi tải sau khi đã gửi, có thể lấy lại kết quả từ hội thoại đã lưu.

![Cài đặt Auto Web, nguồn video, bộ xử lý và số luồng chạy](docs/images/auto-settings.png)

## Chạy từ mã nguồn

Cần Windows, Python 3.12 (môi trường đã kiểm thử), Chrome/Chromium và FFmpeg. Có thể chọn lại đường dẫn trình duyệt và FFmpeg trong **Cài đặt**.

Chạy các lệnh sau từ thư mục project. Nếu `.venv` đã có đủ thư viện, chạy dòng cuối để mở ứng dụng.

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe run_studio.py
```

1. Mở **Tài khoản**, thêm tài khoản Dola, kiểm tra phiên và bật **Dùng chạy**.
2. Nhập prompt và chọn model, thời lượng, tỷ lệ. Bấm **Tạo video ngay** hoặc **Thêm vào bảng** để chuẩn bị một lô.
3. Theo dõi tiến độ trong bảng và nhật ký. Dùng **Thư mục video** để mở đầu ra.

Cấu hình và hàng đợi mặc định nằm ở **data/workspace.json**, nhật ký tác vụ ở **data/task_logs/** và video ở **downloads/**. Có thể đổi thư mục dữ liệu và đầu ra trong Cài đặt. Từ mã nguồn, đặt biến môi trường **STUDIO_DATA_DIR** để mở một workspace riêng.

## Cấu trúc project

| Vị trí | Chức năng |
| --- | --- |
| **run_studio.py**, **studio_qt.py** | Điểm khởi chạy từ mã nguồn và điểm vào cho bản đóng gói. |
| **seedance_auto/ui/** | Cửa sổ Qt, bảng tác vụ, hộp thoại và giao diện quản lý tài khoản. |
| **seedance_auto/accounts/** | Cookie, trạng thái, chọn tài khoản và cấu hình profile. |
| **seedance_auto/browser/** | Khởi tạo trình duyệt, Chrome/Chromium, kết nối profile ngoài và nạp extension. |
| **seedance_auto/dola/** | Thao tác Dola/Seedance, ảnh tham chiếu, luồng tạo video và lấy kết quả hội thoại. |
| **seedance_auto/automation/** | Auto Web, hàng đợi và vòng đời tác vụ. |
| **seedance_auto/proxy/** | Nguồn proxy, cấp proxy theo phiên và kết nối trình duyệt. |
| **seedance_auto/video/** | Tải và kiểm tra dữ liệu video, xử lý FFmpeg và bộ xuất cục bộ. |
| **seedance_auto/** | Cấu hình chung, lưu workspace, nhật ký và kiểm tra tài nguyên phát hành. |
| **extensions/pro/** | Extension Seedance Studio Pro. |
| **build_tools/** | Cấu hình PyInstaller, script Nuitka và công cụ tạo mã kiểm tra toàn vẹn. |
| **tests/**, **examples/**, **samples/** | Kiểm thử, ví dụ chạy và dữ liệu mẫu. |
| **docs/images/** | Ảnh giao diện dùng trong README. |

## Kiểm thử và đóng gói

```powershell
.venv\Scripts\python.exe -m unittest discover -s tests -v
```

Bộ kiểm thử bao gồm hàng đợi, tài khoản, proxy, luồng video, giao diện Qt và extension trên Chromium. Các kiểm thử trình duyệt cần có Chrome/Chromium trên máy.

Cấu hình PyInstaller nằm ở **build_tools/StudioPython_qt.spec**. Để chạy trình đóng gói phát hành Nuitka, chuẩn bị môi trường có Nuitka và pywin32, đặt bộ Chromium trong **browser/**, rồi chạy từ thư mục gốc với đường dẫn FFmpeg.

```powershell
.\build_tools\build_nuitka.ps1 -Py .\.venv\Scripts\python.exe -Ffmpeg 'C:\Tools\ffmpeg\ffmpeg.exe'
```

Giữ nguyên cả thư mục khi giải nén bản phát hành để **SeedanceAuto.exe** tìm thấy trình duyệt, FFmpeg và extension. Xem [hướng dẫn cài đặt bản phát hành](HUONG_DAN_KHACH_HANG.txt).
