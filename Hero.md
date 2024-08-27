
- **Package**: `jsclub.codefest.sdk.model`

- **Mô tả**: Class chứa các method sử dụng để tạo người chơi cũng như kết nối với Server thi đấu.

### **1. getPlayerName**
```java
String getPlayerName()
```
- **Mô tả**: Trả về tên của người chơi.
- **Tham số**: Không có.
- **Trả về**: `playerName` - Tên của người chơi.

### **2. getGameID**
```java
String getGameID()
```
- **Mô tả**: Trả về ID của game.
- **Tham số**: Không có.
- **Trả về**: `gameID` - ID của game.

### **3. getGameMap**
```java
GameMap getGameMap()
```
- **Mô tả**: Trả về tất cả thông tin của game.
- **Tham số**: Không có.
- **Trả về**: `gameMap` - Thông tin của game.

### **4. setOnMapUpdate**
```java
void setOnMapUpdate(Emitter.Listener onMapUpdate)
```
- **Mô tả**: Bạn cần gọi đến hàm này để cập nhật game theo thời gian thực
- **Tham số**:
  - `Emitter.Listener onMapUpdate` : method lắng nghe thông tin từ map
- **Trả về**: Không có

### **5. getInventory**
```java
Inventory getInventory()
```
- **Mô tả**: Lấy thông tin về danh sách vũ khí của người dùng
- **Tham số**: Không có
- **Trả về**:
  - `Inventory`: Danh sách vũ khí của người dùng

### **6. move**
```java
void move(String move)
```
- **Mô tả**: Hàm giúp người dùng di chuyển
- **Tham số**: `move`: Một dãy các chỉ dẫn "lrud..." (left - right - up - down) giúp người dùng di chuyển
- **Trả về**: Không có

### **7. shoot**
```java
void shoot(String direction)
```
- **Mô tả**: Hàm giúp người dùng bắn đạn
- **Tham số**: `direction`: Hướng sẽ bắn
- **Trả về**: Không có

### **8. attack**
```java
void attack(String direction)
```
- **Mô tả**: Hàm giúp người dùng tấn công cận chiến
- **Tham số**: `direction`: Hướng đánh
- **Trả về**: Không có

### **9. throwItem**
```java
void throwItem(String direction)
```
- **Mô tả**: Hàm giúp người bỏ đồ đang cầm trên tay
- **Tham số**: `direction`: Bỏ đồ theo hướng
- **Trả về**: Không có

### **10. pickupItem**
```java
void pickupItem()
```
- **Mô tả**: Hàm giúp người chơi nhặt đồ
- **Tham số**: Không có
- **Trả về**: Không có

### **11. useItem**
```java
void useItem(String itemId)
```
- **Mô tả**: Hàm giúp người chơi sử dụng item
- **Tham số**: `itemId`: id của item
- **Trả về**: Không có

### **12. revokeItem**
```java
void revokeItem(String itemId)
```
- **Mô tả**: Hàm giúp người chơi thu hồi item vào balo
- **Tham số**: `itemId`: id của item
- **Trả về**: Không có
