
- **Package**: `jsclub.codefest.sdk.model`

- **Mô tả**: Class chứa các method sử dụng để tạo người chơi cũng như kết nối với Server thi đấu.

### **1. getGameMap**
```java
GameMap getGameMap()
```
- **Mô tả**: Trả về tất cả thông tin của game.
- **Tham số**: Không có.
- **Trả về**: `gameMap` - Thông tin của game.

### **2. getInventory**
```java
Inventory getInventory()
```
- **Mô tả**: Lấy thông tin về danh sách vũ khí của người dùng
- **Tham số**: Không có
- **Trả về**:
  - `Inventory`: Danh sách vũ khí của người dùng

### **3. move**
```java
void move(String move)
```
- **Mô tả**: Hàm giúp người dùng di chuyển
- **Tham số**: `move`: Một dãy các chỉ dẫn `"lrud..."` (left - right - up - down) giúp người dùng di chuyển
- **Trả về**: Không có

### **4. shoot**
```java
void shoot(String direction)
```
- **Mô tả**: Hàm giúp người dùng vũ khí tầm xa (gun)
- **Tham số**: `direction`: Hướng sẽ bắn (`"l"`/`"r"`/`"u"`/`"d"`)
- **Trả về**: Không có

### **5. attack**
```java
void attack(String direction)
```
- **Mô tả**: Hàm giúp người dùng tấn công cận chiến (melee)
- **Tham số**: `direction`: Hướng đánh (`"l"`/`"r"`/`"u"`/`"d"`)
- **Trả về**: Không có

### **6. throwItem**
```java
void throwItem(String direction, int distance)
```
- **Mô tả**: Hàm giúp người chơi ném vũ khí dạng ném (throwable)
- **Tham số**: 
    - `direction`: Hướng ném vũ khí (`"l"`/`"r"`/`"u"`/`"d"`)
    - `distance`: Khoảng cách ném
- **Trả về**: Không có

### **7. useSpecial**
```java
void useSpecial(String direction)
```
- **Mô tả**: Hàm giúp người chơi dùng vũ khí dạng đặc biệt (special)
- **Tham số**: `direction`: Hướng dùng vũ khí (`"l"`/`"r"`/`"u"`/`"d"`)
- **Trả về**: Không có


### **8. pickupItem**
```java
void pickupItem()
```
- **Mô tả**: Hàm giúp người chơi nhặt đồ (nếu vị trí đồ trùng vị trí người chơi)
- **Tham số**: Không có
- **Trả về**: Không có

### **9. useItem**
```java
void useItem(String itemId)
```
- **Mô tả**: Hàm giúp người chơi sử dụng vật phẩm trị thương (healingItem)
- **Tham số**: `itemId`: id của item
- **Trả về**: Không có

### **10. revokeItem**
```java
void revokeItem(String itemId)
```
- **Mô tả**: Hàm giúp người chơi bỏ đồ ra khỏi túi
- **Tham số**: `itemId`: id của item
- **Trả về**: Không có

### **11. getEffects**
```java
List<Effect> getEffects()
```
- **Mô tả**: Lấy thông tin về danh sách hiệu ứng áp dụng lên người dùng
- **Tham số**: Không có
- **Trả về**:
  - `List<Effect>`: Danh sách hiệu ứng của người dùng
