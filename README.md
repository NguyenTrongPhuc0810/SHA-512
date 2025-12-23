# 🔐 SHA-512 Hash Algorithm Implementation

## 📋 Mô tả

Đây là chương trình **C++** triển khai thuật toán băm mật mã **SHA-512** (Secure Hash Algorithm 512-bit). Chương trình được thiết kế để minh họa chi tiết từng bước hoạt động của thuật toán SHA-512.

## 🧮 Thuật toán SHA-512

SHA-512 là một hàm băm mật mã trong họ SHA-2, tạo ra giá trị hash 512-bit (64 byte). Thuật toán được sử dụng rộng rãi trong:
- Xác thực dữ liệu
- Chữ ký số
- Bảo mật mật khẩu
- Kiểm tra tính toàn vẹn file

## 📁 Cấu trúc Project

```
SHA-512/
├── sha512.cpp     # File source code chính
├── sha512.exe     # File thực thi (đã biên dịch)
└── README.md      # Tài liệu hướng dẫn
```

## 🔧 Các thành phần chính trong code

### 1. Hằng số (Constants)
- **`K[80]`**: Mảng 80 hằng số vòng lặp (round constants), được tính từ căn bậc ba của 80 số nguyên tố đầu tiên
- **`H[8]`**: Mảng 8 giá trị hash khởi tạo (initial hash values), được tính từ căn bậc hai của 8 số nguyên tố đầu tiên

### 2. Các hàm logic bit (Bitwise Operations)

| Hàm | Mô tả | Công thức |
|-----|-------|-----------|
| `ROTR(x, n)` | Right Rotate | `(x >> n) \| (x << (64 - n))` |
| `SHR(x, n)` | Right Shift | `x >> n` |
| `Ch(x, y, z)` | Choose | `(x & y) ^ (~x & z)` |
| `Maj(x, y, z)` | Majority | `(x & y) ^ (x & z) ^ (y & z)` |
| `Sigma0(x)` | Σ₀ | `ROTR(x,28) ^ ROTR(x,34) ^ ROTR(x,39)` |
| `Sigma1(x)` | Σ₁ | `ROTR(x,14) ^ ROTR(x,18) ^ ROTR(x,41)` |
| `sigma0(x)` | σ₀ | `ROTR(x,1) ^ ROTR(x,8) ^ SHR(x,7)` |
| `sigma1(x)` | σ₁ | `ROTR(x,19) ^ ROTR(x,61) ^ SHR(x,6)` |

### 3. Hàm chính `sha512()`
- **Padding**: Thêm bit đệm để message có độ dài chia hết cho 1024 bit
- **Message Schedule**: Mở rộng 16 word thành 80 word (mảng `W[80]`)
- **Compression**: 80 vòng lặp nén với các hằng số K
- **Final Hash**: Cộng kết quả vào giá trị hash H

## 🚀 Cách chạy chương trình

### Yêu cầu
- Trình biên dịch C++ (g++, MinGW, MSVC, Clang, ...)
- Windows/Linux/MacOS

### Biên dịch

**Sử dụng g++:**
```bash
g++ -o sha512 sha512.cpp
```

**Sử dụng MinGW (Windows):**
```bash
g++ -o sha512.exe sha512.cpp
```

**Sử dụng MSVC (Visual Studio):**
```bash
cl sha512.cpp
```

### Chạy chương trình

**Windows:**
```bash
.\sha512.exe
```

**Linux/MacOS:**
```bash
./sha512
```

## 📤 Kết quả đầu ra (Output)

Chương trình sẽ hiển thị các thông tin chi tiết:

1. **Message**: Chuỗi đầu vào (mặc định: `"crypto"`)
2. **Message Schedule Array**: Các giá trị W[0], W[1], W[15], W[16]
3. **Round 0 (R0)**: Trạng thái các biến a, b, c, d, e, f, g, h và kết quả của các hàm Ch, Maj

### Ví dụ output:
```
Message: "crypto"

=== Message Schedule Array ===
W[0]  = 0x63727970746f8000
W[1]  = 0x0000000000000000
W[15] = 0x0000000000000030
W[16] = 0x63727970746f8000

=== Round 0 (R0) ===
a = 0x6a09e667f3bcc908
b = 0xbb67ae8584caa73b
c = 0x3c6ef372fe94f82b
d = 0xa54ff53a5f1d36f1
e = 0x510e527fade682d1
f = 0x9b05688c2b3e6c1f
g = 0x1f83d9abfb41bd6b
h = 0x5be0cd19137e2179

Ch(e,f,g)  = 0x1b05688c2b3e6c1f
Maj(a,b,c) = 0x3a6de672fc94e70b
```

## ⚙️ Tùy chỉnh

Để thay đổi message cần băm, chỉnh sửa dòng 153 trong `sha512.cpp`:

```cpp
string message = "crypto";  
```

## 📚 Tham khảo

- [FIPS 180-4 - Secure Hash Standard](https://csrc.nist.gov/publications/detail/fips/180/4/final)
- [RFC 6234 - US Secure Hash Algorithms](https://tools.ietf.org/html/rfc6234)

