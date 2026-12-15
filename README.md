# Lab 6 – An toàn mạng và giám sát hệ thống

Học phần: Thực hành Bảo mật thông tin nâng cao

| Thông tin | |
|---|---|
| Họ và tên | Trần Minh Nhật |
| MSSV | 1150080068 |
| Lớp | 11CNPM1 |
| Môi trường | Windows 11, Python 3.12.10, Visual Studio Code, Npcap |

## Nội dung nộp

- [Báo cáo thực hành](11CNPM1-Lab15_1150080068-TranMinhNhat.docx)
- [Mã nguồn dạng ZIP](Lab06_1150080068.zip)
- [Mã nguồn xem trực tiếp](lab-06)

## Các bài thực hành

| Bài | Nội dung | Tệp chính trong `lab-06` |
|---|---|---|
| Chuẩn bị | Python cơ bản, kiểm tra môi trường | `hello.py`, `python_co_ban.py`, `kiem_tra_moi_truong.py` |
| 01 | Web Server ba bậc, mã HTTP 200 và 404 | `webserver/` |
| 02 | Đối chiếu IP và MAC của gateway bằng ARP | `netscanner/network_scanner.py` |
| 03 | Bắt gói TCP trên loopback | `netcapture/network_capture.py` |
| 04 | Kiểm tra cổng trước và sau khi dừng server | `portscanner/port_scanner.py` |
| 05 | Quan sát ping, chỉnh sửa bản sao ICMP | `icmp/` |
| 06 | Giám sát hệ thống, gửi thông báo Telegram | `monitor/` |
| Mở rộng | Giao diện Tkinter kiểm tra cổng | `mo_rong/port_gui.py` |

## Cách chạy

Cài Npcap trước khi chạy Bài 02, 03 và 05. Mở PowerShell tại thư mục `lab-06`:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe .\kiem_tra_moi_truong.py
.\.venv\Scripts\python.exe .\webserver\webserver-html.py
```

Sau khi server chạy, mở <http://127.0.0.1:8080/>. Nhấn Ctrl+C để dừng.

## Lưu ý an toàn

- Chỉ thực hành trên `127.0.0.1` và mạng riêng được phép quản lý.
- Gói ICMP đã chỉnh sửa chỉ lưu thành tệp, không gửi lên mạng.
- Token và Chat ID được nhập khi chạy, không lưu trong mã nguồn.
- Không đưa `.venv`, PCAP, log và thông tin đăng nhập lên kho.
