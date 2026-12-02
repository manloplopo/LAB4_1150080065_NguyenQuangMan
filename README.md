# LAB 4: TRAO ĐỔI KHÓA DIFFIE-HELLMAN VÀ TCP SOCKET

- **Sinh viên thực hiện**: Nguyễn Quang Mẫn
- **MSSV**: 1150080065
- **Học phần**: An toàn và Bảo mật Thông tin
- **Môi trường phát triển**: Apache NetBeans IDE 31 (Maven Project), Java Swing, JDK 17

---

## 📌 Trạng thái thực hiện

Dựa trên quá trình triển khai và kiểm thử thực tế trên project `LAB4_DHSocket` (tại `D:\BaoMat\LAB4_DHSocket`, package `week_04`):

- [x] **Bài 4.1**: Giao thức trao đổi khóa Diffie–Hellman (`frm_Alice.java`, `frm_Bob.java`) và Mã hóa DES (`frm_DESCS.java`)
- [x] **Bài 4.2 (CLI)**: Diffie–Hellman kết hợp TCP Socket chạy dòng lệnh (`socket_Server.java`, `socket_Client.java`, `SocketProtocol.java`)
- [x] **Bài 4.2 (Swing)**: Diffie–Hellman kết hợp TCP Socket + AES-GCM giao diện đa luồng (`frm_socket_Server.java`, `frm_socket_Client.java`, `ServerWorker.java`)
- [x] **Lớp tiện ích & DAO**: Đã hoàn thiện `CryptoUtil.java`, `LocalExchange.java`, `FileTextIO.java`, `DbConfig.java`, `HistoryDao.java`
- [x] **Menu chính**: Đã tạo và chạy thử cửa sổ điều hướng `frm_Menu.java`
- [ ] **Kết nối SQL Server & Nhật ký lịch sử**: Trong các ảnh kiểm thử hiện tại chương trình đang chạy ở trạng thái *(Chưa kết nối SQL Server - chưa lưu lịch sử)*; cần kết nối database `LAB4_DHSocket` và bổ sung minh chứng bảng `dbo.EventHistory` trên `frm_LichSu` và SSMS.

---

## 📊 Kết quả thực nghiệm & Kiểm thử

### 1. Bài 4.1 – Giao thức Diffie–Hellman & Mã hóa DES (`Alice` – `Bob` – `DESCS`)
- **Kiểm tra ràng buộc thứ tự sinh khóa**: Bấm `Bob's Key Generate` trước khi Alice tạo khóa $\rightarrow$ hệ thống chặn lại và báo lỗi *"Chưa có tệp D:\BaoMat\LAB4_DHSocket\data_lab4\A.pub. Bên kia phải bấm nút Generate trước."* (đảm bảo Bob sử dụng đúng tham số $p, g$ của Alice).
- **Trao đổi khóa & Đối chiếu vân tay**:
  - Alice tạo cặp khóa DH 2048-bit và lưu `A.pub`; Bob nạp `A.pub`, tạo cặp khóa tương ứng và lưu `B.pub`.
  - Hai bên tính toán **Shared Secret** ($256$ byte) và trích xuất **Vân tay SHA-256** trùng khớp hoàn toàn: `D0D09B7FCAC3B0BF`.
  - Dẫn xuất khóa phiên DES 8-byte (HEX) trùng nhau trên cả hai form: `8CB92C2FF541ADF8` (lưu ra `A.txt` và `B.txt`).
- **Mã hóa & Giải mã DES (`frm_DESCS`)**:
  - Nạp khóa của Alice (`A.txt`), mã hóa bản rõ `"Xin chào"` $\rightarrow$ thu được chuỗi Base64 `5hZr0ZwBBogZPkSSOmW9qJbXbLNtdpY9`.
  - Xóa bản rõ, nạp khóa của Bob (`B.txt`) và bấm `Decrypt` $\rightarrow$ khôi phục nguyên vẹn bản rõ `"Xin chào"`.

### 2. Bài 4.2 – Diffie–Hellman với TCP Socket (CLI & Java Swing)
- **Chế độ dòng lệnh (`socket_Server` & `socket_Client`)**:
  - Client kết nối thành công tới `127.0.0.1:12345`, tự động bắt tay DH và thiết lập vân tay khóa AES: `05484D87D08D314C`.
  - Gửi thông điệp `"xin chao"` $\rightarrow$ mã hóa AES-GCM thành `Y/Q9MxSv+Al+SWDvWHX+p8nuJJq71pNKgcMmNpWHGplokgRa` và ngắt kết nối an toàn bằng lệnh `exit`.
- **Chế độ giao diện đa luồng (`frm_socket_Server` & `frm_socket_Client`)**:
  - **Kiểm tra xung đột cổng**: Khi tiến trình Server CLI đang chiếm cổng `12345`, bấm `Start` trên form `frm_socket_Server` hệ thống bắt ngoại lệ và cảnh báo *"Không mở được cổng: Address already in use: bind"*.
  - **Truyền nhận bảo mật AES-GCM**: Sau khi giải phóng cổng và khởi động Server Swing, Client kết nối thành công với vân tay khóa AES `EEBCDA58BC563CE3`. Gửi thông điệp tiếng Việt có dấu `"Xin chào nhé"` ($12$ ký tự) $\rightarrow$ mã hóa và truyền đi chuỗi Base64 `msT4VjA+FjdcaN9lHsjV3kZqKid+EMHahZ+u0i3M/elKyow0DNbTann+`.

---

## 🚀 Hướng dẫn sử dụng chương trình

### Bước 1: Chuẩn bị cơ sở dữ liệu (SQL Server)
1. Mở **SQL Server Configuration Manager**, bật giao thức **TCP/IP**, cấu hình cổng `14333` tại mục `IPAll`, sau đó Restart dịch vụ SQL Server.
2. Mở **SSMS**, chạy file `01_Tao_CSDL.sql` để tạo database `LAB4_DHSocket` và bảng `dbo.EventHistory`.
3. Chạy file `02_Tao_User_SQL.sql` để tạo tài khoản `lab4_user` (mật khẩu: `LabUser@2026`) và cấp quyền `SELECT, INSERT`.

### Bước 2: Chạy ứng dụng trên NetBeans
1. Mở project `LAB4_DHSocket` trong Apache NetBeans IDE, nhấn `Shift + F11` (**Clean and Build**) để tải thư viện `mssql-jdbc`.
2. **Chạy toàn bộ hệ thống qua Menu chính**:
   - Nhấn **`F6` (Run Project)** để mở cửa sổ điều hướng `frm_Menu`.
   - Mở **Kết nối SQL Server** $\rightarrow$ nhập mật khẩu `LabUser@2026` $\rightarrow$ bấm **Test Connection**.
   - Mở lần lượt các chức năng **4.1 Alice**, **4.1 Bob**, **4.1 DESCS** và **4.2 Socket Server**, **4.2 Socket Client** để thực hiện trao đổi khóa và truyền tin.
   - Bấm **Xem lịch sử** (`frm_LichSu`) để kiểm tra nhật ký sự kiện được ghi nhận trong database.
3. **Chạy độc lập từng form / CLI**:
   - Chuột phải vào file tương ứng trong package `week_04` $\rightarrow$ chọn **Run File** (`Shift + F6`). *(Lưu ý: Với chế độ CLI, phải chạy `socket_Server.java` trước rồi mới chạy `socket_Client.java`)*.

---

## 🔧 Ghi chú cần bổ sung để hoàn thiện hồ sơ nộp bài
1. **Bài 4.2 (`frm_socket_Server`)**: Bổ sung ảnh chụp màn hình phía Server Swing sau khi đã bấm `Start` thành công và hiển thị dòng nhật ký giải mã bản rõ `"Xin chào nhé"` từ Client.
2. **SQL Server & Nhật ký (`frm_LichSu`)**: Thực hiện kết nối SQL Server qua form `frm_KetNoiSQL` (nhập mật khẩu `LabUser@2026`), chạy lại các thao tác ở Bài 4.1 và 4.2 để sinh dữ liệu vào bảng `dbo.EventHistory`, sau đó chụp ảnh giao diện `frm_LichSu` cùng kết quả chạy script `03_Kiem_Tra.sql` trên SSMS.
