# LAB 4: TRAO ĐỔI KHÓA DIFFIE-HELLMAN VÀ TCP SOCKET
## 1. Tính năng chính

* **Bài 4.1 – Giao thức Diffie-Hellman & DES (`frm_Alice`, `frm_Bob`, `frm_DESCS`):**
  * Alice và Bob tạo cặp khóa Diffie-Hellman 2048-bit (dùng chung tham số $p, g$), trao đổi khóa công khai qua thư mục cục bộ `data_lab4/` (`A.pub`, `B.pub`).
  * Tự tính bí mật chung (*Shared Secret*) và đối chiếu dấu vân tay **SHA-256** (16 ký tự HEX) để phát hiện tấn công MITM.
  * Dẫn xuất khóa **DES 8 byte** (`A.txt`, `B.txt`) và thực hiện mã hóa/giải mã thông điệp (**DES/CBC/PKCS5Padding**), hỗ trợ lưu/mở file `.txt`.
* **Bài 4.2 – Diffie-Hellman với TCP Socket (`socket_Server`, `socket_Client`, `frm_socket_Server`, `frm_socket_Client`):**
  * Hỗ trợ cả giao diện dòng lệnh (**CLI**) và giao diện đồ họa (**Java Swing** với luồng nền `ServerWorker` giúp không treo UI).
  * Tự động bắt tay Diffie-Hellman khi Client kết nối đến Server (cổng mặc định `12345`), dẫn xuất khóa **AES 16 byte** riêng cho từng phiên.
  * Toàn bộ thông điệp tiếng Việt (UTF-8) được mã hóa bằng **AES/GCM/NoPadding** trước khi gửi qua mạng.
* **Quản lý lịch sử thao tác với SQL Server (`frm_KetNoiSQL`, `frm_LichSu`):**
  * Ghi nhận các sự kiện thao tác (`GENERATE_KEY`, `MAKE_SECRET`, `ENCRYPT`, `DECRYPT`, `START`, `CONNECT`, `SEND`, `RECEIVE`...) vào bảng `dbo.EventHistory`.
  * **Nguyên tắc bảo mật:** Không lưu bản rõ (*plaintext*), không lưu khóa riêng (*private key*) hay bí mật chung (*shared secret*) xuống cơ sở dữ liệu hoặc mã nguồn.

## 2. Cấu trúc dự án

```text
LAB4_DHSocket/
├── pom.xml                           # Cấu hình Maven & thư viện mssql-jdbc
├── run-menu.cmd                      # Script chạy nhanh giao diện chính (Windows)
├── data_lab4/                        # Tự động tạo khi chạy (chứa A.pub, B.pub, A.txt, B.txt)
├── 01_Tao_CSDL.sql                   # Script tạo database LAB4_DHSocket và bảng EventHistory
├── 02_Tao_User_SQL.sql               # Script tạo tài khoản lab4_user và cấp quyền
├── 03_Kiem_Tra.sql                   # Script truy vấn đối chiếu dữ liệu trong SSMS
└── src/main/java/week_04/
    ├── CryptoUtil.java               # Tiện ích DH, SHA-256, DES-CBC, AES-GCM, HEX/Base64
    ├── LocalExchange.java            # Đọc/ghi khóa công khai và khóa DES trong data_lab4/
    ├── FileTextIO.java               # Hộp thoại Mở/Lưu file .txt (UTF-8)
    ├── DbConfig.java                 # Quản lý cấu hình kết nối JDBC SQL Server
    ├── HistoryDao.java               # Thao tác INSERT/SELECT với bảng dbo.EventHistory
    ├── SocketProtocol.java           # Giao thức bắt tay DH và kênh truyền AES-GCM
    ├── ServerWorker.java             # Luồng nền lắng nghe kết nối cho Socket Server Swing
    ├── socket_Server.java            # TCP Socket Server (CLI)
    ├── socket_Client.java            # TCP Socket Client (CLI)
    ├── frm_Menu.java                 # Cửa sổ menu chính (Main Class)
    ├── frm_Alice.java                # Giao diện trao đổi khóa phía Alice
    ├── frm_Bob.java                  # Giao diện trao đổi khóa phía Bob
    ├── frm_DESCS.java                # Giao diện mã hóa/giải mã DES
    ├── frm_socket_Server.java        # Giao diện TCP Socket Server
    ├── frm_socket_Client.java        # Giao diện TCP Socket Client
    ├── frm_KetNoiSQL.java            # Giao diện cấu hình & kiểm tra kết nối SQL Server
    └── frm_LichSu.java               # Giao diện xem lịch sử thao tác từ SQL Server
```

## 3. Yêu cầu môi trường

* **Java Development Kit (JDK):** Phiên bản 17 trở lên.
* **Apache Maven:** Đã cài đặt hoặc dùng tích hợp sẵn trong NetBeans / VS Code.
* **Microsoft SQL Server** & **SQL Server Management Studio (SSMS)**.
* **Thư viện ngoài:** `com.microsoft.sqlserver:mssql-jdbc:12.8.1.jre11` (tự động tải qua `pom.xml`).

## 4. Cài đặt cơ sở dữ liệu (SQL Server)

1. Mở **SSMS**, đăng nhập bằng *Windows Authentication*.
2. Mở và chạy (**F5**) lần lượt 2 file script:
   * `01_Tao_CSDL.sql` — Tạo database `LAB4_DHSocket` và bảng `dbo.EventHistory`.
   * `02_Tao_User_SQL.sql` — Tạo tài khoản `lab4_user` (mật khẩu mặc định: `LabUser@2026`) và cấp quyền `SELECT, INSERT`.
3. **Bật TCP/IP và cổng `14333`:**
   * Mở **SQL Server Configuration Manager** → **SQL Server Network Configuration** → **Protocols for MSSQLSERVER/SQLEXPRESS**.
   * Bật (**Enable**) mục **TCP/IP**.
   * Nhấp đúp **TCP/IP** → tab **IP Addresses** → kéo xuống mục **IPAll**: xóa trống *TCP Dynamic Ports*, nhập `14333` vào *TCP Port* → **Apply** → **OK**.
   * Vào **SQL Server Services** → nhấp phải **SQL Server** → chọn **Restart**.

## 5. Hướng dẫn chạy chương trình

### Cách 1: Chạy trên VS Code / Command Line
Mở Terminal tại thư mục gốc của project và chạy script có sẵn:
```cmd
.\run-menu.cmd
```
Hoặc chạy trực tiếp bằng lệnh Maven:
```bash
mvn clean compile exec:java
```

### Cách 2: Chạy trên Apache NetBeans
1. Mở project `LAB4_DHSocket`.
2. Nhấn **Shift + F11** (*Clean and Build*) để tải thư viện `mssql-jdbc` và biên dịch.
3. Nhấn **F6** (*Run Project*) để khởi chạy cửa sổ chính `frm_Menu`.

## 6. Trình tự thao tác chuẩn

1. **Kết nối SQL Server:**
   * Trên `frm_Menu`, chọn **Kết nối SQL Server**.
   * Kiểm tra thông số (`127.0.0.1`, Port `14333`, Database `LAB4_DHSocket`, User `lab4_user`), nhập Password `LabUser@2026` → bấm **Test Connection**.
2. **Trao đổi khóa Alice – Bob (Bài 4.1):**
   * Mở cùng lúc **4.1 Alice** và **4.1 Bob**.
   * Thực hiện đúng thứ tự: Alice bấm **Alice's Key Generate** → Bob bấm **Bob's Key Generate** → Alice bấm **Bob's Key Display** & Bob bấm **Alice's Key Display** → Cả hai bấm **Make Secret Key** → Cả hai bấm **Encrypt Secret Key**.
   * *Kết quả:* Vân tay SHA-256 và Khóa DES (HEX) ở hai bên trùng khớp nhau.
3. **Mã hóa DES (Bài 4.1):**
   * Mở **4.1 DESCS** → bấm **Open Alice's Key** → nhập *Plaintext* → bấm **Encrypt**.
   * Xóa *Plaintext* → bấm **Open Bob's Key** → bấm **Decrypt** để kiểm tra bản rõ khôi phục chính xác.
4. **TCP Socket Server – Client (Bài 4.2):**
   * Mở **4.2 Socket Server** (Port `12345`) → bấm **Start**.
   * Mở **4.2 Socket Client** (`127.0.0.1:12345`) → bấm **Connect** → nhập thông điệp → bấm **Send to Server**.
   * *Kết quả:* Vân tay khóa AES hai bên trùng nhau; Server hiển thị cả bản mã (*Ciphertext*) và bản rõ (*Plaintext*) sau khi giải mã.
5. **Xem lịch sử:**
   * Chọn **Xem lịch sử** trên `frm_Menu` (hoặc chạy `03_Kiem_Tra.sql` trong SSMS) để đối chiếu danh sách các thao tác đã thực hiện.

## 7. Xử lý lỗi thường gặp

| Lỗi / Hiện tượng | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| `The TCP/IP connection to port 14333 has failed` | Chưa bật TCP/IP hoặc chưa đặt cổng `14333` | Bật TCP/IP, đặt `TCP Port = 14333` ở mục `IPAll` trong Configuration Manager và Restart SQL Server. |
| `Login failed for user 'lab4_user'` | Sai mật khẩu hoặc chưa bật Mixed Mode | Kiểm tra mật khẩu `LabUser@2026`, bật *SQL Server and Windows Authentication mode* trong SSMS Properties rồi Restart. |
| `No suitable driver found for jdbc:sqlserver` | Thiếu thư viện `mssql-jdbc` | Kiểm tra `pom.xml` và chạy lại `mvn clean compile` (hoặc *Clean and Build*). |
| `Chưa có tệp ... A.pub` | Bob tạo khóa trước Alice | Alice phải bấm **Alice's Key Generate** trước để tạo tham số $p, g$. |
| Vân tay SHA-256 của Alice và Bob khác nhau | Một bên bấm Generate lại sau khi bên kia đã đọc khóa | Làm lại đúng thứ tự: Generate (Alice → Bob) → Display → Make Secret Key. |
| `Address already in use: bind` | Cổng `12345` đang bị tiến trình Server cũ chiếm | Bấm **Stop** ở cửa sổ Server cũ hoặc đổi sang cổng khác. |
| `Connection refused` | Server chưa chạy hoặc bị tường lửa chặn | Bấm **Start** ở Server trước; nếu chạy 2 máy khác nhau cần cho phép Java qua Windows Firewall. |
