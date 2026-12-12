CHẠY VÀ KIỂM THỬ LAB 1: MÃ HÓA ĐỐI XỨNG CỔ ĐIỂN

## 1. Cấu trúc Project (`D:\LAB1`)

```text
D:\LAB1\
│   pom.xml                            (Maven, Java 17, mssql-jdbc 12.8.1.jre11)
│   run-menu.cmd                       (Chạy nhanh giao diện chính frm_Menu)
│   HUONG_DAN_CHAY_LAB1.md
│
├───03_SQL_SERVER\
│       01_Tao_CSDL.sql                (Tạo database LAB1_MaHoaCoDien và bảng dbo.history)
│       02_Tao_Login_MAU.sql           (Tạo login/user lab1_user / LabUser@2026 và cấp quyền)
│       03_Kiem_Tra_Du_Lieu.sql        (Truy vấn kiểm tra & thống kê bảng dbo.history trong SSMS)
│
└───src\
    ├───main\java\week_01\
    │       FileTextIO.java            (Hộp thoại Open/Save tệp .txt UTF-8)
    │       CaesarCipher.java          (Bài 1.1 - Mã Caesar)
    │       VigenereCipher.java        (Bài 1.2 - Mã Vigenère)
    │       RailFenceCipher.java       (Bài 1.3 - Mã Rail Fence)
    │       PlayfairCipher.java        (Bài 1.4 - Mã Playfair 5x5)
    │       TranspositionCipher.java   (Bài 1.5 - Mã hoán vị cột)
    │       AutokeyCipher.java         (Bài 1.6 - Mã Autokey)
    │       CipherTongHop.java         (Nâng cao 01 - Điều phối 6 thuật toán)
    │       DbConfig.java              (Lưu thông tin kết nối JDBC SQL Server trong bộ nhớ)
    │       HistoryDao.java            (Ghi/đọc bảng dbo.history)
    │       AttackDemos.java           (Nâng cao 02 - Brute Force, Frequency, Known Plaintext)
    │       frm_Menu.java              (Cửa sổ chính - Run Project F6)
    │       frm_Caesar.java            (Giao diện 1.1 Caesar)
    │       frm_Vigenere.java          (Giao diện 1.2 Vigenère)
    │       frm_RailFence.java         (Giao diện 1.3 Rail Fence)
    │       frm_Playfair.java          (Giao diện 1.4 Playfair)
    │       frm_Transposition.java     (Giao diện 1.5 Transposition)
    │       frm_Autokey.java           (Giao diện 1.6 Autokey)
    │       frm_TongHop.java           (Giao diện Nâng cao 01 - Tổng hợp 6 thuật toán)
    │       frm_TanCong.java           (Giao diện Nâng cao 02 - Phân tích / Tấn công)
    │       frm_KetNoiSQL.java         (Giao diện cấu hình kết nối SQL Server)
    │       frm_LichSu.java            (Giao diện xem bảng dbo.history)
    │
    └───test\java\week_01\
            Lab1MandatoryTest.java     (Kiểm thử tự động toàn bộ 1.1–1.6, Nâng cao 01–02, SQL & 11 Form)
## 2. Mở và chạy bằng NetBeans hoặc Script

- **Cách 1 — Chạy nhanh bằng script:**
  Mở (double-click) `D:\LAB1\run-menu.cmd` hoặc chạy trong PowerShell tại `D:\LAB1`:
  ```powershell
  .\run-menu.cmd
- **Cách 2 — Chạy bằng Maven (PowerShell / CMD):**
  ```powershell
  mvn compile exec:java
- **Cách 3 — Mở bằng NetBeans:**
  1. **File -> Open Project...** (`Ctrl+Shift+O`) -> chọn `D:\LAB1` (`LAB1_MaHoaCoDien`).
  2. Chuột phải project `LAB1_MaHoaCoDien` -> **Set as Main Project**, bấm **F6** (**Run Project**) để mở `frm_Menu`.
  3. Hoặc chuột phải từng form `frm_*.java` -> **Run File** (`Shift + F6`).

## 3. Lưu ý kết nối SQL Server

- Cơ sở dữ liệu `LAB1_MaHoaCoDien` (bảng `dbo.history`) và tài khoản `lab1_user` (mật khẩu `LabUser@2026`) đã được tạo sẵn trên SQL Server mặc định (`MSSQLSERVER`, cổng **`1433`**).
- Trên máy hiện tại dịch vụ `SQL Server (SQLEXPRESS)` (cổng `14333`) đang dừng, nên form **Kết nối SQL Server** (`frm_KetNoiSQL`) đặt sẵn:
  - **Server:** `127.0.0.1`
  - **Port:** `1433` *(nếu mang bài sang máy phòng thực hành chạy `SQLEXPRESS`, sửa ô Port thành `14333`)*
  - **Database:** `LAB1_MaHoaCoDien`
  - **User:** `lab1_user`
  - **Password:** gõ `LabUser@2026` -> bấm **Test Connection**.

## 4. Chạy kiểm thử tự động

Tại thư mục `D:\LAB1`:
```powershell
mvn test-compile exec:java "-Dexec.mainClass=week_01.Lab1MandatoryTest" "-Dexec.classpathScope=test"
```
(Nếu muốn kiểm thử cả thao tác ghi/đọc thực tế vào `dbo.history`, thêm tham số `"-Dexec.args=--sql-write"`.)
