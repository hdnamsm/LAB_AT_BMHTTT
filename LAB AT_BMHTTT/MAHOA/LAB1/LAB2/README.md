CHẠY VÀ KIỂM THỬ LAB 2: MÃ HÓA ĐỐI XỨNG HIỆN ĐẠI

## 1. Cấu trúc Project đã hoàn thành đầy đủ 100%

d:\LAB2\
│   pom.xml
│   01_Tao_CSDL.sql
│   02_Tao_Tai_Khoan_SQL.sql
│   03_Kiem_Tra_Du_Lieu.sql
│   HUONG_DAN_CHAY_LAB2.md
│
├───LAB2_Python\
│       aes_cbc_gui.py           (Bài nâng cao 02 - Python AES-CBC Tkinter)
│
└───src\
    ├───main\java\week_02\
    │       CipherUtil.java       (Tiện ích byte, Base64, Hex, PBKDF2)
    │       DbConfig.java         (Cấu hình kết nối SQL Server)
    │       FileTextIO.java       (Lưu / mở tệp .txt UTF-8)
    │       HistoryDao.java       (Thao tác bảng dbo.crypto_history)
    │       UserDao.java          (Đăng ký / đăng nhập PBKDF2 + salt)
    │       DESCipher.java        (Bài 2.1: DES/CBC/PKCS5Padding + IV ngẫu nhiên)
    │       TripleDESCipher.java  (Bài 2.2: TripleDES CBC + khóa 24 byte)
    │       AESCipher.java        (Bài 2.3: AES-256 GCM)
    │       RC4Cipher.java        (Bài 2.4: RC4 KSA/PRGA hiển thị Hex)
    │       TwofishCipher.java    (Bài 2.5: Twofish CBC BouncyCastle)
    │       AESCTRCipher.java     (Bài 2.6: Nâng cao 01 - AES-256 CTR)
    │       frm_Menu.java         (Cửa sổ chính menu các bài thực hành)
    │       frm_DES.java          (Giao diện DES)
    │       frm_TripleDES.java    (Giao diện TripleDES)
    │       frm_AES.java          (Giao diện AES + Đăng ký / Đăng nhập)
    │       frm_RC4.java          (Giao diện RC4)
    │       frm_Twofish.java      (Giao diện Twofish + Sinh IV)
    │       frm_AES_CTR.java      (Giao diện AES-CTR + Sinh Key/Nonce)
    │       frm_KetNoiSQL.java    (Giao diện kết nối SQL Server)
    │       frm_LichSu.java       (Giao diện xem lịch sử thao tác)
    │
    └───test\java\week_02\
            Lab2MandatoryTest.java (Kiểm thử tự động toàn bộ yêu cầu Bảng 2.1)
## 2. Cách chạy chương trình trong NetBeans

1. Mở NetBeans, chọn project **LAB2_MaHoaHienDai**.
2. Bấm phím **F6** (hoặc nhấp phải chuột vào project chọn **Run**):
   - NetBeans sẽ khởi chạy cửa sổ chính: **frm_Menu**.
3. Bạn có thể bấm vào từng nút trên menu để mở form tương ứng:
   - **2.1 DES**: Mở `frm_DES`
   - **2.2 TripleDES**: Mở `frm_TripleDES`
   - **2.3 AES + Login**: Mở `frm_AES`
   - **2.4 RC4**: Mở `frm_RC4`
   - **2.5 Twofish**: Mở `frm_Twofish`
   - **2.6 Nâng cao - AES-CTR**: Mở `frm_AES_CTR`
   - **Kết nối SQL Server**: Mở `frm_KetNoiSQL`
   - **Xem lịch sử**: Mở `frm_LichSu`
4. Hoặc bạn có thể nhấp phải chuột vào bất kỳ file form nào (`frm_*.java`) rồi chọn **Run File** (phím tắt `Shift + F6`) để chạy riêng form đó.

## 3. Cách chạy Bài nâng cao 02 (Python AES-CBC Tkinter)

1. Mở Command Prompt hoặc Terminal:powershell
py d:\LAB2\LAB2_Python\aes_cbc_gui.py
*(hoặc `py C:\BaoMat\LAB2_Python\aes_cbc_gui.py`)*

2. Để chạy kiểm thử tự động (self-test):`powershell
py d:\LAB2\LAB2_Python\aes_cbc_gui.py --self-test
Kết quả hiển thị: `SELF-TEST OK: 4 thông điệp mã hóa/giải mã đúng, sai khóa bị phát hiện.`
## 4. Chạy kiểm thử tự động toàn bộ Ciphers & Forms (Bảng 2.1 trong PDF)

Bạn có thể chạy lệnh sau tại thư mục `d:\LAB2`:
```powershell
mvn test-compile exec:java "-Dexec.mainClass=week_02.Lab2MandatoryTest" "-Dexec.classpathScope=test"
Kiểm thử bao gồm:
- **2.1 DES**: Hai lần mã hóa cho 2 bản mã khác nhau (IV ngẫu nhiên), giải mã ra đúng x ban đầu.
- **2.2 TripleDES**: Khóa 24 ký tự mã hóa/giải mã chuẩn xác; khóa 23 ký tự bị từ chối báo lỗi.
- **2.4 RC4**: Plaintext `Plaintext`, Key `Key` cho bản mã HEX chính xác `BBF316E8D940AF0AD3`.
- **2.5 Twofish**: Khóa tùy ý, sinh IV 16 byte ngẫu nhiên, lưu và mở tệp khôi phục đúng định dạng `IV=...`.
- **2.6 AES-CTR**: Không đệm, độ dài bản rõ (41 byte) == độ dài bản mã (41 byte).
- **2.3 AES-GCM**: Mã hóa xác thực và chống giả mạo toàn vẹn dữ liệu.
- **Tất cả các Form Swing**: Khởi tạo và hiển thị chuẩn không lỗi.
