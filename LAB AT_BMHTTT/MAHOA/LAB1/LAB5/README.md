# LAB 5: HÀM BĂM – CHỨNG CHỈ SỐ – BCRYPT

## 1. Cấu trúc Project (`D:\LAB5`)

```text
D:\LAB5\
│   pom.xml                        (Maven, Java 17, mssql-jdbc 12.8.1.jre11, bcprov/bcpkix 1.78.1, jbcrypt 0.4)
│   run-menu.cmd                   (Chạy nhanh giao diện chính frm_Menu)
│   HUONG_DAN_CHAY_LAB5.md
│
├───03_SQL_SERVER\
│       01_TAO_CSDL.sql            (Tạo database LAB5_HamBam và 3 bảng HashHistory, PasswordUsers, CertificateHistory)
│       02_TAO_TAI_KHOAN.sql       (Tạo login/user lab5_user / LabUser@2026 và cấp quyền SELECT, INSERT)
│       03_KIEM_TRA.sql            (Truy vấn kiểm tra dữ liệu 3 bảng trong SSMS)
│
├───data_lab5\
│       hopdong.txt                (Tệp mẫu để kiểm thử Bài 5.3 File Hash)
│
└───src\
    ├───main\java\week_05\
    │       HashUtil.java          (Hàm băm dùng chung MD5/SHA-1/SHA-256/SHA-512 cho chuỗi & tệp)
    │       FileTextIO.java        (Hộp thoại Open/Save tệp .txt UTF-8)
    │       DbConfig.java          (Lưu thông tin kết nối JDBC SQL Server trong bộ nhớ)
    │       HistoryDao.java        (Ghi/đọc bảng dbo.HashHistory và dbo.CertificateHistory)
    │       MD5Util.java           (Bài 5.1 - MD5 128-bit)
    │       SHAUtil.java           (Bài 5.2 - SHA-1, SHA-256, SHA-512)
    │       FileHashUtil.java      (Bài 5.3 - Kiểm tra toàn vẹn tệp .sha256)
    │       SSLUtil.java           (Bài 5.4 - Chứng chỉ X.509 tự ký RSA 2048 + SHA256withRSA)
    │       BCryptUtil.java        (Bài 5.5 - Băm & xác minh mật khẩu BCrypt cost 12)
    │       UserDao.java           (Bài 5.5 - Đăng ký / đăng nhập bảng dbo.PasswordUsers)
    │       frm_Menu.java          (Cửa sổ chính - Run Project F6)
    │       frm_MD5.java           (Giao diện 5.1 MD5)
    │       frm_SHA.java           (Giao diện 5.2 SHA)
    │       frm_FileHash.java      (Giao diện 5.3 Kiểm tra toàn vẹn tệp)
    │       frm_SSL.java           (Giao diện 5.4 Chứng chỉ X.509)
    │       frm_BCrypt.java        (Giao diện 5.5 BCrypt + Register/Login SQL)
    │       frm_KetNoiSQL.java     (Giao diện cấu hình kết nối SQL Server)
    │       frm_LichSu.java        (Giao diện xem bảng dbo.HashHistory)
    │
    └───test\java\week_05\
            Lab5MandatoryTest.java (Kiểm thử tự động toàn bộ Bài 5.1–5.5, SQL JDBC và 8 Form Swing)



## 2. Cách chạy giao diện chính (`frm_Menu`)

- **Cách 1 — Chạy nhanh bằng script:**
  Mở (double-click) `D:\LAB5\run-menu.cmd` hoặc chạy trong PowerShell tại `D:\LAB5`:
  ```powershell
  .\run-menu.cmd
- **Cách 2 — Chạy bằng Maven (PowerShell / CMD):**
  ```powershell
  mvn compile exec:java
- **Cách 3 — Mở bằng NetBeans:**
  1. **File -> Open Project...** -> chọn `D:\LAB5` (`LAB5_HamBam`).
  2. Bấm **F6** (**Run Project**) để mở `frm_Menu`, hoặc nhấp phải từng form -> **Run File** (`Shift + F6`).

## 3. Lưu ý kết nối SQL Server (Đã tạo sẵn CSDL & tài khoản)

- Cơ sở dữ liệu `LAB5_HamBam` (gồm `dbo.HashHistory`, `dbo.PasswordUsers`, `dbo.CertificateHistory`) và tài khoản `lab5_user` (mật khẩu `LabUser@2026`) **đã được tạo sẵn** trên SQL Server mặc định (`MSSQLSERVER` cổng **`1433`**).
- Trên máy hiện tại dịch vụ `SQL Server (SQLEXPRESS)` (cổng `14333`) đang dừng, nên form **Kết nối SQL Server** (`frm_KetNoiSQL`) được đặt sẵn:
  - **Server:** `127.0.0.1`
  - **Port:** `1433` *(nếu mang bài sang máy phòng thực hành chạy `SQLEXPRESS`, chỉ cần sửa lại thành `14333`)*
  - **Database:** `LAB5_HamBam`
  - **User:** `lab5_user`
  - **Password:** gõ `LabUser@2026` -> bấm **Test Connection**.

## 4. Chạy kiểm thử tự động

Tại thư mục `D:\LAB5`:
```powershell
mvn test-compile exec:java "-Dexec.mainClass=week_05.Lab5MandatoryTest" "-Dexec.classpathScope=test"
(Nếu muốn kiểm thử cả thao tác ghi/đọc thực tế vào 3 bảng SQL Server, thêm tham số `-Dexec.args=--sql-write`.)

