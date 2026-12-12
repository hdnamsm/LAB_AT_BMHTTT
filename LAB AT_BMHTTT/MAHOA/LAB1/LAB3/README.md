 CHẠY VÀ KIỂM THỬ LAB 3: MÃ HÓA KHÓA CÔNG KHAI

## 1. Cấu trúc Project (`D:\LAB3`)

```text
D:\LAB3\
│   pom.xml                            (Maven, Java 17, mssql-jdbc 12.8.1.jre11)
│   run-menu.cmd                       (Chạy nhanh giao diện chính frm_Menu)
│   HUONG_DAN_CHAY_LAB3.md
│
├───03_SQL_SERVER\
│       01_Tao_CSDL.sql                (Tạo database LAB3_MaHoaKhoaCongKhai và bảng dbo.History)
│       02_Tao_TaiKhoan_LAB.sql        (Tạo login/user lab3_user / LabUser@2026 và cấp quyền SELECT, INSERT)
│       03_KiemTra_LichSu.sql          (Truy vấn kiểm tra & thống kê bảng dbo.History trong SSMS)
│
└───src\
    ├───main\java\week_03\
    │       CryptoSupport.java         (Tiện ích dùng chung: Base64, UTF-8, AES-GCM, HKDF, định dạng tệp khóa)
    │       FileTextIO.java            (Hộp thoại Open/Save tệp .txt UTF-8)
    │       DbConfig.java              (Lưu thông tin kết nối JDBC SQL Server trong bộ nhớ)
    │       HistoryDao.java            (Ghi/đọc bảng dbo.History)
    │       RSACipher.java             (Bài 3.1/3.2 - RSA-OAEP SHA-256 2048 & 3072 bit)
    │       RSADemo.java               (Bài 3.1 - Chương trình console chạy qua Output)
    │       ECCCipher.java             (Bài 3.3 - ECC secp256r1 kiểu ECIES: ECDH + HKDF + AES-GCM)
    │       RSA_AES_Cipher.java        (Bài 3.4 - Hệ mã lai RSA-2048 + AES-256-GCM)
    │       ECCSignature.java          (Bài 3.5 - Chữ ký số SHA256withECDSA)
    │       frm_Menu.java              (Cửa sổ chính - Run Project F6)
    │       frm_RSA.java               (Giao diện 3.2 RSA)
    │       frm_ECC.java               (Giao diện 3.3 ECC)
    │       frm_RSA_AES.java           (Giao diện 3.4 Hệ mã lai RSA + AES)
    │       frm_ECC_Signature.java     (Giao diện 3.5 Chữ ký số ECDSA)
    │       frm_KetNoiSQL.java         (Giao diện cấu hình kết nối SQL Server)
    │       frm_LichSu.java            (Giao diện xem bảng dbo.History)
    │
    └───test\java\week_03\
            Lab3MandatoryTest.java     (Kiểm thử tự động toàn bộ Bài 3.1–3.5, SQL JDBC và 7 Form Swing)

## 2. Mở và chạy bằng NetBeans hoặc Script

- **Cách 1 — Chạy nhanh bằng script:**
  Mở (double-click) `D:\LAB3\run-menu.cmd` hoặc chạy trong PowerShell tại `D:\LAB3`:
  ```powershell
  .\run-menu.cmd
  ```
- **Cách 2 — Chạy bằng Maven (PowerShell / CMD):**
  ```powershell
  mvn compile exec:java
  ```
  Chạy riêng Bài 3.1 (Console `RSADemo`):
  ```powershell
  mvn compile exec:java "-Dexec.mainClass=week_03.RSADemo"
  ```
- **Cách 3 — Mở bằng NetBeans:**
  1. **File -> Open Project...** (`Ctrl+Shift+O`) -> chọn `D:\LAB3` (`LAB3_MaHoaKhoaCongKhai`).
  2. Chuột phải project `LAB3_MaHoaKhoaCongKhai` -> **Set as Main Project**, bấm **F6** (**Run Project**) để mở `frm_Menu`.
  3. Riêng Bài 3.1 (`RSADemo.java`) hoặc từng form riêng lẻ: chuột phải tệp -> **Run File** (`Shift + F6`).

## 3. Lưu ý kết nối SQL Server

- Cơ sở dữ liệu `LAB3_MaHoaKhoaCongKhai` (bảng `dbo.History`) và tài khoản `lab3_user` (mật khẩu `LabUser@2026`) đã được tạo sẵn trên SQL Server mặc định (`MSSQLSERVER`, cổng **`1433`**).
- Cấu hình kết nối được lưu tại tệp `D:\LAB3\db.properties` và được `DbConfig` **tự động nạp ngay khi khởi động**, nên dù chạy từ `frm_Menu` (`F6`) hay chạy riêng lẻ từng form (`frm_RSA`, `frm_ECC`, `frm_RSA_AES`, `frm_ECC_Signature`, `frm_LichSu`, `RSADemo` bằng `Shift + F6`), mọi thao tác đều tự động lưu vào bảng `dbo.History`.
- Trên máy hiện tại dịch vụ `SQL Server (SQLEXPRESS)` (cổng `14333`) đang dừng, nên cấu hình mặc định là:
  - **Server:** `127.0.0.1`
  - **Port:** `1433` *(nếu mang bài sang máy phòng thực hành chạy `SQLEXPRESS`, sửa ô Port thành `14333` trong form `frm_KetNoiSQL` rồi bấm **Test Connection** để lưu lại cấu hình mới)*
  - **Database:** `LAB3_MaHoaKhoaCongKhai`
  - **User:** `lab3_user`
  - **Password:** `LabUser@2026`

## 4. Chạy kiểm thử tự động

Tại thư mục `D:\LAB3`:
```powershell
mvn test-compile exec:java "-Dexec.mainClass=week_03.Lab3MandatoryTest" "-Dexec.classpathScope=test"
```
(Nếu muốn kiểm thử cả thao tác ghi/đọc thực tế vào `dbo.History`, thêm tham số `"-Dexec.args=--sql-write"`.)
