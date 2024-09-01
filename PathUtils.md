
- **Package**: `jsclub.codefest.sdk.model`

- **Mô tả**: Class chứa các method hỗ trợ người chơi.

### **1. getGameMap**
```java
String getShortestPath(GameMap gameMap, List<Node> restrictedNodes, Node current, Node target, boolean skipDarkArea)
```
- **Mô tả**: Hàm trả về 1 dãy chỉ dẫn là đường đi ngắn nhất để đi từ node `current` đến node `target`
- **Tham số**: 
    + `gameMap`: Thông tin về game mà người dùng cần truyền vào
    + `restrictedNodes`: Danh sách những node mà người dùng cần truyền vào để giúp bot né. (Bình xăng, trap...)
    + `current`: Vị trí hiện tại của người dùng
    + `target`: Vị trí của người dùng muốn đến
    + `skipDarkArea`: Nếu truyền vào false, bot sẽ không đi ra khỏi bo, và ngược lại.
- **Trả về**: 
    + `String`: Một dãy các chỉ dẫn liên tiếp để đi từ vị trí `current` đến vị trí `target`
    + Nếu người dùng hiện tại ở vị trí (x, y), sẽ có 4 hướng:
         + `l`: bot sẽ rẽ trái `(x - 1, y)`
         + 'r': bot sẽ rẽ phải `(x + 1, y)`
         + 'u': bot sẽ đi lên trên `(x, y + 1)`
         + 'd': bot sẽ đi xuống dưới `(x, y - 1)`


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
- **Tham số**: `move`: Một dãy các chỉ dẫn "lrud..." (left - right - up - down) giúp người dùng di chuyển
- **Trả về**: Không có

### **4. shoot**
```java
void shoot(String direction)
```
- **Mô tả**: Hàm giúp người dùng bắn đạn
- **Tham số**: `direction`: Hướng sẽ bắn
- **Trả về**: Không có

### **5. attack**
```java
void attack(String direction)
```
- **Mô tả**: Hàm giúp người dùng tấn công cận chiến
- **Tham số**: `direction`: Hướng đánh
- **Trả về**: Không có

### **6. throwItem**
```java
void throwItem(String direction)
```
- **Mô tả**: Hàm giúp người bỏ đồ đang cầm trên tay
- **Tham số**: `direction`: Bỏ đồ theo hướng
- **Trả về**: Không có

### **7. pickupItem**
```java
void pickupItem()
```
- **Mô tả**: Hàm giúp người chơi nhặt đồ
- **Tham số**: Không có
- **Trả về**: Không có

### **8. useItem**
```java
void useItem(String itemId)
```
- **Mô tả**: Hàm giúp người chơi sử dụng item
- **Tham số**: `itemId`: id của item
- **Trả về**: Không có

### **9. revokeItem**
```java
void revokeItem(String itemId)
```
- **Mô tả**: Hàm giúp người chơi thu hồi item vào balo
- **Tham số**: `itemId`: id của item
- **Trả về**: Không có
