# **Inventory**
**Mô tả**: Kho đồ của người chơi, chứa thông tin các vũ khí như súng, cận chiến, vũ khí ném, vũ khí đặc biệt; thông tin trang bị và vật phẩm trị thương.

### **1. getGun**
```java
Weapon getGun()
```
- **Mô tả**: Lấy thông tin vũ khí tầm xa trong kho đồ.

### **2. getMelee**
```java
Weapon getMelee()
```
- **Mô tả**: Lấy thông tin vũ khí cận chiến trong kho đồ.

### **3. getThrowable**
```java
Weapon getThrowable()
```
- **Mô tả**: Lấy thông tin vũ khí ném trong kho đồ.

### **4. getSpecial**
```java
Weapon getSpecial()
```
- **Mô tả**: Lấy thông tin vũ khí đặc biệt trong kho đồ.

### **5. getListHealingItem**
```java
List<HealingItem> getListHealingItem()
```
- **Mô tả**: Lấy danh sách thông tin vật phẩm trị thương trong kho đồ.

### **6. getArmor**
```java
Armor getArmor()
```
- **Mô tả**: Lấy danh sách thông tin giáp trong kho đồ.

### **7. getHelmet**
```java
Armor getHelmet()
```
- **Mô tả**: Lấy danh sách thông tin mũ trong kho đồ.
 
# **Element**
**Mô tả**: Bao gồm các thành phần trong trò chơi, bao gồm `player`, `npc`, `weapon`, `obstacle`,...

### **1. getId**
```java
String getId()
```
- **Mô tả**: Lấy id của thành phần.

### **2. getType**
```java
ElementType getType()
```
- **Mô tả**: Lấy phân loại của thành phần.

### **3. getX / getY**
```java
int getX()
int getY()
```
- **Mô tả**: Lấy vị trí x, y của thành phần.

# **Weapon**
**Mô tả**: Thông tin vũ khí, có 4 loại vũ khí là `gun`, `melee`, `throwable`, `special`

### **1. getPoint**
```java
int getPickupPoints()
```
- **Mô tả**: Lấy ra điểm số nhận được khi nhặt vũ khí.

### **2. getDamage**
```java
int getDamage()
```
- **Mô tả**: Lấy ra sát thương của vũ khí lên người chơi khác.

### **3. getRarity**
```java
int getRarity()
```
- **Mô tả**: Lấy ra độ hiếm của vũ khí.

### **4. getCooldown**
```java
int getCooldown()
```
- **Mô tả**: Lấy ra thời gian hồi giữa mỗi lần sử dụng.

### **5. getUseCounts**
```java
int getUseCounts()
```
- **Mô tả**: Lấy ra số lần sử dụng tối đa của vũ khí.

### **6. getRange**
```java
int getRange()
```
- **Mô tả**: Lấy ra phạm vi sử dụng vũ khí.

### **7. getHitPoints**
```java
int getHitPoins()
```
- **Mô tả**: Lấy ra số điểm nhận được khi vũ khí đánh trúng 1 mục tiêu.

### **8. getExplosionRange**
```java
int getExplosionRange()
```
- **Mô tả**: Lấy ra phạm vi nổ của vũ khí (chỉ áp dụng vũ khí ném).

### **9. getAttackRange**
```java
AttackRange getAttackRange()
```
- **Mô tả**: Lấy ra tầm đánh của vũ khí.

### **10. getBullet**
```java
Bullet getBullet()
```
- **Mô tả**: Lấy ra thông tin đạn của vũ khí.

### **11. getEffects**
```java
List<Effect> getEffects()
```
- **Mô tả**: Lấy ra danh sách effects mà vũ khí có thể gây ra.

# **Player**
**Mô tả**: Thông tin người chơi.

### **1. getID**
```java
String getID()
```
- **Mô tả**: Lấy ra ID của người chơi.

### **2. getInventory**
```java
List<ItemData> getInventory()
```
- **Mô tả**: Lấy ra danh sách Item trong inventory của người chơi.

### **3. getCanBeSeenBy**
```java
List<String> getCanBeSeenBy()
```
- **Mô tả**: Lấy ra danh sách ID player có thể nhìn thấy người chơi này.

### **4. getScore**
```java
int getScore()
```
- **Mô tả**: Lấy ra số điểm hiện tại của người chơi.

### **5. getHealth**
```java
Float getHealth()
```
- **Mô tả**: Lấy ra số máu hiện tại của người chơi.

### **6. getEffects**
```java
List<Effect> getEffects()
```
- **Mô tả**: Lấy ra danh sách hiệu ứng đang áp dụng lên người chơi.

# Enemy
### **1. getDamage**
```java
int getDamage()
```
- **Mô tả**: Lấy ra sát thương của kẻ thù.

# Ally
### **1. getHp**
```java
int getHp()
```
- **Mô tả**: Lấy ra lượng HP hồi phục cho Hero của đồng minh.

### **2. getCooldown**
```java
int getCooldown()
```
- **Mô tả**: Lấy ra thời gian hồi giữa mỗi lần hồi phục của đồng minh.

# Armor
### **1. getHealthPoint**
```java
int getHealthPoint()
```
- **Mô tả**: Lấy ra số HP của trang bị.

### **2. getDamageReduce**
```java
int getDamageReduce()
```
- **Mô tả**: Lấy ra phần trăm giảm sát thương của trang bị.

# HealingItem
### **1. getHealingHP**
```java
int getHealingHP()
```
- **Mô tả**: Lấy ra số máu được hồi trong 1 khoảng thời gian.

### **2. getUsageTime**
```java
double getUsageTime()
```
- **Mô tả**: Lấy ra thời gian cần để dùng vật phẩm.

### **3. getPoint**
```java
int getPoint()
```
- **Mô tả**: Lấy ra số điểm nhận được khi sử dụng vật phẩm.

### **4. getDuration**
```java
int getDuration()
```
- **Mô tả**: Lấy ra thời gian duy trì hiệu lực của vật phẩm.

### **5. getRarity**
```java
int getRarity()
```
- **Mô tả**: Lấy ra độ hiếm của vật phẩm.

### **6. getEffects**
```java
ArrayList<Effect> getEffects()
```
- **Mô tả**: Lấy ra dang sách mảng các hiệu ứng Hero nhận khi sử dụng vật phẩm.
