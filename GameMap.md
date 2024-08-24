- **Package**: `jsclub.codefest.sdk.model`

- **Mô tả**: Class chứa các method sử dụng để người chơi lấy, cập nhật thông tin của map.

## **Constructor**:
```java
GameMap()
```

## **Methods**:

### **1. updateOnInitMap**
```java
void updateOnInitMap(Object arg)
```
- **Mô tả**: Khởi tạo map.
- **Tham số**:
  - `arg`
- **Trả về**: Không có
### **2. updateOnUpdateMap**
```java
void updateOnUpdateMap(Object arg)
```
- **Mô tả**: Cập nhật map.
- **Tham số**:
  - `arg`
- **Trả về**: Không có
### **3. getElementByIndex**
```java
Element getElementByIndex(int x, int y)
```
- **Mô tả**: Lấy Element ở vị trí x, y được truyền vào.
- **Tham số**:
  - `x`: vị trí x
  - `y`: vị trí y
- **Trả về**: 
  - `Element`: Element

### **4. getAllGun / getAllMelee / getAllThrowable **
```java
List<Weapon> getAllGun()
List<Weapon> getAllMelee()
List<Weapon> getAllThrowable()
```
- **Mô tả**: Lấy thông tin tất cả vũ khí loại `Gun` / `Melee` / `Throwable` tương ứng trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Weapon>`: Danh sách vũ khí loại `Gun` / `Melee` / `Throwable` tương ứng

### **5. getListWeapons**
```java
List<Weapon> getListWeapons()
```
- **Mô tả**: Lấy thông tin tất cả vũ khí trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Weapon>`: Danh sách vũ khí

### **6. getMapSize**
```java
int getMapSize()
```
- **Mô tả**: Lấy độ rộng của map
- **Tham số**: Không có
- **Trả về**: 
  - `int`: độ rộng của map

### **7. getDarkAreaSize**
```java
int getDarkAreaSize()
```
- **Mô tả**: Lấy độ rộng vùng tối của map
- **Tham số**: Không có
- **Trả về**: 
  - `int`: độ rộng vùng tối của map

![image](https://github.com/user-attachments/assets/00c2d77e-d5df-4f79-b977-0e84fcded08e)

### **8. getListEnemies**
```java
List<Enemy> getListEnemies()
```
- **Mô tả**: Lấy thông tin tất cả `Enemy`(kẻ thù gây sát thương) trên bản đồ 
- **Tham số**: Không có
- **Trả về**: 
  - `List<Enemy>`: danh sách kẻ thù

### **9. getListIndestructibleObstacles / getListTraps / getListChests**
```java
List<Obstacle> getListIndestructibleObstacles()
List<Obstacle> getListTraps()
List<Obstacle> getListChests()
```
- **Mô tả**: Lấy thông tin tất cả `Obstacle`(vật cản) gồm chướng ngại vật không thể phá hủy, bẫy và rương trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Obstacle>`: danh sách vật cản

### **10. getListHealingItems**
```java
List<HealingItem> getListHealingItems()
```
- **Mô tả**: Lấy thông tin tất cả vật phẩm chữa bệnh trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<HealingItem>`: danh sách vật phẩm chữa bệnh

### **11. getListArmors**
```java
List<Armor> getListArmors()
```
- **Mô tả**: Lấy thông tin tất cả trang bị trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Armor>`: danh sách trang bị

### **12. getListBullets**
```java
List<Bullet> getListBullets()
```
- **Mô tả**: Lấy thông tin tất cả đạn trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Bullet>`: danh sách đạn 

### **13. getOtherPlayerInfo**
```java
List<Player> getOtherPlayerInfo()
```
- **Mô tả**: Lấy thông tin tất cả các chơi khác(trừ mình) trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Player>`: danh sách người chơi 

### **14. getCurrentPlayer**
```java
Player getCurrentPlayer()
```
- **Mô tả**: Lấy thông tin của người chơi mình điều khiển.
- **Tham số**: Không có
- **Trả về**: 
  - `Player`: thông tin người chơi 