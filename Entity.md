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

### **5. getListSupportItem**
```java
List<SupportItem> getListSupportItem()
```
- **Mô tả**: Lấy danh sách thông tin vật phẩm hỗ trợ trong kho đồ.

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

### **1. getPickupPoints**
```java
int getPickupPoints()
```
- **Mô tả**: Lấy ra điểm số nhận được khi nhặt vũ khí.

### **2. getHitPoints**
```java
int getHitPoins()
```
- **Mô tả**: Lấy ra số điểm nhận được khi vũ khí đánh trúng 1 mục tiêu.

### **3. getCooldown**
```java
int getCooldown()
```
- **Mô tả**: Lấy ra thời gian hồi giữa mỗi lần sử dụng.

### **4. getDamage**
```java
int getDamage()
```
- **Mô tả**: Lấy ra sát thương của vũ khí lên người chơi khác.

### **5. getRange**
```java
int[] getRange()
```
- **Mô tả**: Lấy ra một mảng 2 phần tử mô tả phạm vi sử dụng vũ khí. Có dạng {a, b}.
- **Ví dụ**: range {3, 1}.
![image](https://github.com/user-attachments/assets/8297cd2d-e0cb-4523-81f8-c6056957b1e5)

### **6. getExplodeRange**
```java
int getExplodeRange()
```
- **Mô tả**: Lấy ra phạm vi nổ của vũ khí (chỉ áp dụng vũ khí ném).

### **7. getSpeed**
```java
int getSpeed()
```
- **Mô tả**: Lấy ra tốc độ đạn(cell/s). (áp dụng với súng, vũ khí ném, vũ khí đặc biệt)

### **8. getUseCount**
```java
int getUseCount()
```
- **Mô tả**: Lấy ra số lần sử dụng tối đa của vũ khí.

# **Player**
**Mô tả**: Thông tin người chơi.

### **1. getID**
```java
String getID()
```
- **Mô tả**: Lấy ra ID của người chơi.

### **2. getScore**
```java
int getScore()
```
- **Mô tả**: Lấy ra số điểm hiện tại của người chơi.

### **3. getHealth**
```java
Float getHealth()
```
- **Mô tả**: Lấy ra số máu hiện tại của người chơi.

# Enemy
### **1. getDamage**
```java
int getDamage()
```
- **Mô tả**: Lấy ra sát thương của kẻ thù.

# Ally
### **1. getHealingHP**
```java
int getHealingHP()
```
- **Mô tả**: Lấy ra lượng HP hồi phục cho Hero của đồng minh.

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

# SupportItem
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