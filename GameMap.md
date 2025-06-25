- **Package**: `jsclub.codefest.sdk.model`

- **Mô tả**: Class chứa các method sử dụng để người chơi lấy, cập nhật thông tin của map.


### **1. getElementByIndex**
```java
Element getElementByIndex(int x, int y)
```
- **Mô tả**: Lấy Element ở vị trí x, y được truyền vào.
- **Tham số**:
  - `x`: vị trí x
  - `y`: vị trí y
- **Trả về**: 
  - `Element`: Element

### **2. getMapSize**
```java
int getMapSize()
```
- **Mô tả**: Lấy độ rộng của map
- **Tham số**: Không có
- **Trả về**: 
  - `int`: độ rộng của map

### **3. getSafeZone**
```java
int getSafeZone()
```
- **Mô tả**: Lấy bán kính vùng an toàn (tính từ tâm của map)
- **Tham số**: Không có
- **Trả về**: 
  - `int`: bán kính vùng an toàn của map

### **4. getListWeapons**
```java
List<Weapon> getListWeapons()
```
- **Mô tả**: Lấy thông tin tất cả vũ khí trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Weapon>`: danh sách vũ khí

### **5. getAllGun / getAllMelee / getAllThrowable/ getAllSpecial**
```java
List<Weapon> getAllGun()
List<Weapon> getAllMelee()
List<Weapon> getAllThrowable()
List<Weapon> getAllSpecial()
```
- **Mô tả**: Lấy thông tin tất cả vũ khí loại `Gun` / `Melee` / `Throwable` / `Special` tương ứng trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Weapon>`: danh sách vũ khí loại `Gun` / `Melee` / `Throwable` / `Special` tương ứng

### **6. getListEnemies**
```java
List<Enemy> getListEnemies()
```
- **Mô tả**: Lấy thông tin tất cả `Enemy`(kẻ thù gây sát thương) trên bản đồ 
- **Tham số**: Không có
- **Trả về**: 
  - `List<Enemy>`: danh sách kẻ thù

### **7. getListAllies**
```java
List<Ally> getListAllies()
```
- **Mô tả**: Lấy thông tin tất cả `Ally`(NPC đồng minh) trên bản đồ 
- **Tham số**: Không có
- **Trả về**: 
  - `List<Ally>`: danh sách đồng minh

### **8. getListObstaclesInit**
```java
List<Obstacle> getListObstaclesInit()
```
- **Mô tả**: Lấy thông tin tất cả `Obstacle` và `Trap` cố định trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Obstacle>`: danh sách obstacle

### **9. getListObstaclesUpdate**
```java
List<Obstacle> getListObstaclesUpdate()
```
- **Mô tả**: Lấy thông tin tất cả `Obstacle` không cố định trên bản đồ
- **Tham số**: Không có
- **Trả về**: 
  - `List<Obstacle>`: danh sách obstacle

### **10. getListChests**
```java
List<Obstacle> getListChests()
```
- **Mô tả**: Lấy thông tin tất cả `Chess` trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Obstacle>`: danh sách rương

### **11. getListTraps**
```java
List<Obstacle> getListTraps()
```
- **Mô tả**: Lấy thông tin tất cả `Trap` không cố định trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Obstacle>`: danh sách bẫy

### **12. getObstaclesByTag**
```java
List<Obstacle> getObstaclesByTag(String tag)
```
- **Mô tả**: Lấy thông tin về tất cả Obstacle không cố định trên bản đồ theo mỗi loại thuộc tính của nó.
- **Tham số**: `tag`:  Thẻ thuộc tính: 
  - `"DESTRUCTIBLE"`
  - `"TRAP"`
  - `"CAN_GO_THROUGH"`
  - `"CAN_SHOOT_THROUGH"`
  - `"PULLABLE_ROPE"`
  - `"HERO_HIT_BY_BAT_WILL_BE_STUNNED"`.
- **Trả về**: 
  - `List<Obstacle>`: danh sách obstacle theo thuộc tính tương ứng

### **13. getListHealingItems**
```java
List<HealingItem> getListHealingItems()
```
- **Mô tả**: Lấy thông tin tất cả vật phẩm chữa bệnh trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<HealingItem>`: danh sách vật phẩm chữa bệnh

### **14. getListArmors**
```java
List<Armor> getListArmors()
```
- **Mô tả**: Lấy thông tin tất cả trang bị trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Armor>`: danh sách trang bị

### **15. getListBullets**
```java
List<Bullet> getListBullets()
```
- **Mô tả**: Lấy thông tin tất cả đạn trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Bullet>`: danh sách đạn 

### **16. getOtherPlayerInfo**
```java
List<Player> getOtherPlayerInfo()
```
- **Mô tả**: Lấy thông tin tất cả các chơi khác(trừ mình) trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Player>`: danh sách người chơi 

### **17. getCurrentPlayer**
```java
Player getCurrentPlayer()
```
- **Mô tả**: Lấy thông tin của người chơi mình điều khiển.
- **Tham số**: Không có
- **Trả về**: 
  - `Player`: thông tin người chơi 

### **18. getHeroInventory**
```java
Inventory getHeroInventory()
```
- **Mô tả**: Lấy thông tin kho đồ của người chơi.
- **Tham số**: Không có
- **Trả về**: 
  - `Inventory`: Inventory người chơi

### **19. getHeroEffect**
```java
List<Effect> getHeroEffect()
```
- **Mô tả**: Lấy thông tin hiệu ứng đang áp dụng lên người chơi.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Effect>`: danh sách hiệu ứng