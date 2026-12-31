# Bài thực hành 10 – Secure Group Multicast & ABAC Policy Simulator

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Mô tả bài tập

### Bài tập thuộc chương

**Lecture 10 – Security Mechanisms, Management, and Practice**

Giáo trình: Tanenbaum & van Steen (2nd Edition), Chapter 9 & 12 extensions.

Nguồn đề: slide 36–40 của bài giảng (trang PDF 41–45) và dòng Lecture 10 trong bảng Group 2 - Midterm Exam Labs.

### Đề bài như đã giao

| Mục | Nội dung trong bảng bài tập |
|---|---|
| Lab Assignment Title | Secure Group Multicast & ABAC Policy Simulator |
| Language / Stack | Python, Java, or Go (Sockets + AES-GCM) |
| Architecture & Core Technical Task | Key Controller managing LKH binary tree across 8 multicast clients (O(log N) Join/Leave), AES-256-GCM, and ABAC engine. |
| Key Deliverables | Key Server & client code, forward/backward secrecy verification trace, design report. |
| Grading Rubric | • LKH Binary Tree & Rekeying Logic (35%): Implements O(log N) Join (Forward Secrecy) and Leave (Backward Secrecy) rekeying.<br>• AES Multicast Encryption & Decryption (30%): Encrypts multicast payloads using AES-256-GCM with active root group key.<br>• ABAC Policy Engine Evaluation (25%): Enforces Subject, Action, and Time attributes before dispatching messages.<br>• Code Structure & Design Report (10%): Clean socket/tree implementation and verification checklist report. |

Nội dung trên slide:

> **Slide 36: Practical Lab Overview: Secure Group Multicast & Access Control Simulator**
>
> **Assignment Title & Objectives**
> - Title: Secure Group Multicast & ABAC Policy Simulator.
> - Language: Python, Java, or Go.
> - Goal: Implement a Key Graph Controller managing dynamic group membership rekeying and ABAC policy evaluation.
>
> **Key System Requirements**
> 1. Implement LKH Binary Key Tree for dynamic group rekeying (Join/Leave).
> 2. Encrypt multicast payloads using AES-256-GCM with root group key.
> 3. Implement ABAC Policy Engine verifying Subject, Action, and Time attributes.
> 4. Log console traces showing O(log N) rekey message exchanges.

> **Slide 37: Lab Architecture: LKH Key Tree Server & Client Group Nodes**
>
> **Server Architecture**
> - Key Server process hosts LKH Binary Tree in memory.
> - Tracks Member IDs, Leaf Positions, and Node KEKs.
> - Exposes Socket API for Member Join, Leave, and Multicast Message Dispatch.
>
> **Client Node Architecture**
> - Group Client process connects via TCP socket.
> - Stores local key array (Leaf Key + Path KEKs + Root Group Key).
> - Listens for multicast rekey messages and updates local key holdings dynamically.

> **Slide 38: Lab Implementation Details: Socket Messages, AES Rekeying, and ABAC Policy**
>
> **LKH Rekey Message Format**
> - Header: MSG_TYPE (JOIN/LEAVE), REKEY_NODE_ID.
> - Payload: Encrypted array of {Node_ID, New_KEK} blocks encrypted under child keys.
> - Clients parse message, locate block matching held child key, and decrypt new path KEKs.
>
> **ABAC Policy Engine Integration**
> - Policy Engine checks client attributes before dispatching multicast message.
> - Rule: ALLOW IF Client.Role == 'Publisher' AND Time >= 08:00 AND Time <= 18:00.

> **Slide 39: Lab Expected Console Trace Log & Sample Output**
>
> **Sample Terminal Console Trace Log**
> ```text
> [KEY_SERVER] LKH Binary Tree Initialized (N=8 Members, Height h=3).
> [CLIENT_3] Joining Group... LKH Rekey Sent: 3 Encrypted Blocks.
> [KEY_SERVER] Multicast Dispatch: AES-256 Payload Encrypted under Root Key K_0.
> [CLIENT_7] Leaving Group... Executing Backward Secrecy Rekey.
> [KEY_SERVER] Generated 6 Rekey Blocks (d*h = 2*3). Revoked Client_7.
> [CLIENT_1] Received Rekey Msg -> Updated Path Keys to Root Key K_0_New.
> [ABAC_ENGINE] Policy Evaluation PASSED -> Multicast Delivered.
> ```
>
> **Verification Checklist**
> - Verify departing members cannot decrypt new multicast messages.
> - Verify new joining members cannot decrypt past recorded messages.

> **Slide 40: Lab Evaluation Rubric & Course Progress Summary**
>
> **Lab Grading Rubric**
> - LKH Binary Tree & Rekeying Logic (35%)
> - AES Multicast Encryption & Decryption (30%)
> - ABAC Policy Engine Evaluation (25%)
> - Code Structure & Design Report (10%)
>
> **Action Item:** Submit Secure Group Multicast Lab source code and design report.

### Yêu cầu bằng tiếng Việt

Viết chương trình gồm một Key Server và tám client nhóm giao tiếp qua TCP.

1. Quản lý khóa nhóm bằng cây khóa nhị phân LKH, đổi khóa khi thành viên tham gia hoặc rời nhóm với số block O(log N).
2. Mã hóa nội dung multicast bằng AES-256-GCM với khóa gốc của nhóm.
3. Kiểm tra chính sách ABAC theo Subject, Action và Time trước khi phát tin. Chỉ Publisher được phát, trong khoảng 08:00 đến 18:00.
4. Chứng minh thành viên đã rời không đọc được tin mới và thành viên mới không đọc được tin cũ.

Sản phẩm cần nộp gồm mã Key Server và client, trace kiểm chứng forward/backward secrecy, báo cáo thiết kế.

### Đối chiếu yêu cầu

| Yêu cầu | Vị trí trong repo |
|---|---|
| Cây khóa LKH, đổi khóa Join/Leave | [lkh.py](secure_group_lab/lkh.py), [server.py](secure_group_lab/server.py) |
| Client giữ khóa lá, KEK trên đường đi và khóa gốc | [client.py](secure_group_lab/client.py), lớp KeyRing trong [lkh.py](secure_group_lab/lkh.py) |
| Multicast bằng AES-256-GCM | [crypto.py](secure_group_lab/crypto.py), phần 1 trong [ảnh](screenshots/group.png) |
| ABAC: Subject, Action, Time | [policy.py](secure_group_lab/policy.py), phần 3 trong [ảnh](screenshots/group.png) |
| Hai mục Verification Checklist | phần 2 trong [ảnh](screenshots/group.png), [summary.txt](evidence/summary.txt) |
| Trace số block O(log N) | [console.txt](evidence/console.txt), [summary.json](evidence/summary.json) |
| Báo cáo thiết kế | [BaoCao_Lab10_N23DCCN030.pdf](report/BaoCao_Lab10_N23DCCN030.pdf) |

## 3. Cách thực hiện

```text
                 K0                 khóa gốc, mã hóa multicast
          K1            K2
       K3     K4     K5     K6
      C1 C2  C3 C4  C5 C6  C7 C8    khóa lá của từng client
```

- **Cây khóa:** mỗi client giữ bốn khóa trên đường từ lá đến gốc. Key Server giữ cả cây.
- **Join:** server thay các khóa trên đường của thành viên mới. Mỗi nhánh cũ nhận một block mã hóa, tổng cộng h = 3 block.
- **Leave:** server thay các khóa mà thành viên rời nhóm từng biết. Cách tối giản cần 5 block. Bài này đổi thêm khóa lá của node anh em để có d × h = 6 block như slide 39.
- **Multicast:** nội dung mã hóa một lần bằng AES-256-GCM với khóa gốc hiện tại.
- **ABAC:** server chỉ phát tin khi người gửi đang trong nhóm, có vai trò Publisher, hành động là MULTICAST và giờ server trong khoảng 08:00–18:00.

**Về thuật ngữ.** Đề gọi Join là Forward Secrecy và Leave là Backward Secrecy. Nhiều tài liệu khác dùng hai tên này theo chiều ngược lại. README và báo cáo giữ cách gọi của đề và luôn nói rõ chiều thời gian:

| Sự kiện | Cách gọi trong đề | Điều được kiểm chứng |
|---|---|---|
| Join | Forward Secrecy | Thành viên mới không đọc được tin phát trước khi vào nhóm |
| Leave | Backward Secrecy | Thành viên đã rời không đọc được tin phát sau khi rời nhóm |

[Báo cáo thiết kế](report/BaoCao_Lab10_N23DCCN030.pdf)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12. Mở PowerShell tại thư mục gốc của bài và cài thư viện cryptography vào môi trường riêng.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m secure_group_lab
```

Demo mở một Key Server và tám client TCP rồi đóng lại khi xong. Giờ 10:00 và 19:00 trong phần ABAC là giờ kiểm thử đặt ở server.

## 5. Kết quả thực hiện

- Client_3 vào nhóm với 3 block đổi khóa. Khóa mới không giải mã được tin phát trước đó.
- Client_7 rời nhóm với 6 block. Khóa cũ cùng cả 6 block vẫn không giải mã được tin mới, bảy client còn lại đọc đúng.
- Client_1 (Publisher) phát tin được lúc 10:00. Yêu cầu của Client_2 (Subscriber), hành động WRITE và yêu cầu lúc 19:00 đều bị từ chối.

![Join, Leave, kiểm chứng giải mã và quyết định ABAC](screenshots/group.png)

[Trace](evidence/console.txt) · [Tóm tắt](evidence/summary.txt) · [Chi tiết JSON](evidence/summary.json)

## 6. Kiểm thử

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

26/26 kiểm thử đạt, gồm phần đo số block với cây 8, 16, 32 và 64 lá.
