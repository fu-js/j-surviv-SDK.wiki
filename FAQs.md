# Các lỗi phổ biến thường gặp
***

## 1. Lỗi JDK
- **Mô tả:** Không run được code copy từ Getting Started.
- **Minh họa:**
![image](https://github.com/user-attachments/assets/2efec62b-23d9-4b7b-911d-b19f7e41cd05)
- **Giải pháp:** Vui lòng sử dụng JDK 20 trở lên.

***

## 2. Lỗi chưa import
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

## 4. Lỗi Not Connected?
- **Mô tả:** Bot không join được game dù id đã nhập đúng, góc trên bên phải game có chữ "Not connected".
- **Minh hoạ:**
 
![image](https://github.com/user-attachments/assets/ce269170-a124-4d80-9356-dc6dab5f3048)
- **Giải pháp:** Check lại mạng của máy chạy game(yêu cầu máy có mạng), nếu vẫn có mạng thì cần đổi wifi khác hoặc bật vpn (1.1.1.1) sau đó chạy lại game (có chữ connected thì đã thành công)

## 5. Có thể pause game không?
- Người chơi có thể bấm phím "esc" để pause và tiếp tục game.

## 6. Người chơi có thể chơi mà không cần code không?
- Game không hỗ trợ tính năng chơi bằng tay cầm hoặc bộ điều khiển khác.

## 7. Làm thế nào để test được nhiều user
- **Mô tả:** Team muốn thêm các bot khác vào để test trong cùng 1 game.
- **Giải pháp:** Để dùng các test user, các Bot này cần có SECRET_KEY khác nhau và sẽ được BTC gửi đến cho các đội thi.
Ví dụ
```
private static final String SECRET_KEY = "*secretkey do BTC cung cấp*";


