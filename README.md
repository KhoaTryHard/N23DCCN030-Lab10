# Bài thực hành 10 – Secure Group Multicast & ABAC

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Nội dung bài tập

Quản lý khóa nhóm cho tám client khi có thành viên tham gia hoặc rời nhóm. Kiểm tra ai được gửi multicast và thành viên nào có thể đọc nội dung.

## 3. Cách thực hiện

Key Server duy trì cây khóa nhị phân LKH và đổi các khóa trên đường tới gốc khi thành viên thay đổi. Nội dung được mã hóa bằng AES-256-GCM với khóa nhóm hiện hành. Trước khi gửi, ABAC kiểm tra tư cách thành viên, vai trò Publisher, hành động MULTICAST và giờ server từ 08:00 đến 18:00.

[Báo cáo thiết kế](BaoCao_Lab10.pdf) · [Kết quả demo](evidence/summary.txt)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12. Mở PowerShell tại thư mục gốc của bài và cài thư viện cryptography trong môi trường riêng.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m secure_group_lab
```

Demo chạy một Key Server cùng tám client TCP. Các mốc giờ trong phần ABAC là dữ liệu kiểm thử của server.

## 5. Kết quả thực hiện

Client_3 tham gia với 3 block đổi khóa và không đọc được tin trước đó. Khi Client_7 rời nhóm, server tạo 6 block, chỉ 7 thành viên còn lại đọc được tin mới. Đây là số block mã hóa, tách biệt với số byte và số lần truyền TCP. Lúc 10:00, Publisher được phát tin. Subscriber, hành động WRITE và yêu cầu lúc 19:00 đều bị từ chối.

![Join, Leave, đổi khóa và quyết định ABAC](screenshots/group.png)

## 6. Kiểm thử

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

26/26 kiểm thử đạt. Chạy lặp thêm 10 lần ca ngắt bộ điều khiển để kiểm tra việc thu hồi tiến trình.
