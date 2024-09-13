# Các lỗi phổ biến thường gặp
***

### 1. Lỗi JDK
- **Mô tả:** Không run được code copy từ Getting Started.
- **Minh họa:**
![image](https://github.com/user-attachments/assets/2efec62b-23d9-4b7b-911d-b19f7e41cd05)
- **Giải pháp:** Vui lòng sử dụng JDK 20 trở lên.

***

### 2. Lỗi chưa import
- **Mô tả:** Bị đỏ code copy từ Getting Started.
- **Minh họa:**
![image](https://github.com/user-attachments/assets/28ea1c9d-cae4-4282-a534-e21a7cac814a)
- **Giải pháp:** Lỗi chưa import thư viện. Cách khắc phục phổ biến là di chuyển vào những chỗ đỏ và nhấn tổ hợp phím Alt Enter, sau đó chọn import.

***


## 3. Lỗi phiên bản SDK
- **Mô tả:** Import thư viện bị lỗi.
- **Minh họa:**
![image](https://github.com/user-attachments/assets/148381b2-1263-430e-b5ef-fe6d523a3527)
- **Giải pháp:** Update phiên bản mới nhất của SDK.

***

## 4. Có thể pause game không?
- Game hiện tại không hỗ trợ tính năng pause game.

## 5. Người chơi có thể chơi mà không cần code không?
- Game không hỗ trợ tính năng chơi bằng tay cầm hoặc bộ điều khiển khác.

### 6. Làm thế nào để test được nhiều user
- **Mô tả:** Team muốn thêm các bot khác vào để test nhưng ko xác thực được.
- **Giải pháp:** Để dùng các test user, các Bot này cần có `PLAYER_NAME` bắt đầu với `test-` và một mật khẩu bất kỳ (giá trị nào cũng được).
Ví dụ
```
private static final String PLAYER_NAME = "test-01";
private static final String PLAYER_KEY = "matkhaungaunhien";
```