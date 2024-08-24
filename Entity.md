# **Inventory**
**Mô tả**: Kho đồ của người chơi, chứ thông tin các vũ khí như súng, cận chiến, vũ khí ném; thông tin trang bị và vật phẩm trị thương.
## Contructor:
```Java
Inventory()
```
## Method:
### **1. getGun**
```java
Weapon getGun()
```
- **Mô tả**: Lấy thông tin vũ khí tầm xa trong kho đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `Weapon`: vũ khí

### **2. getMelee**
```java
Weapon getMelee()
```
- **Mô tả**: Lấy thông tin vũ khí cận chiến trong kho đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `Weapon`: vũ khí

### **3. getListThrowable**
```java
List<Weapon> getListThrowable()
```
- **Mô tả**: Lấy danh sách thông tin vũ khí ném trong kho đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Weapon>`: danh sách vũ khí

### **4. getListHealingItem**
```java
List<HealingItem> getListHealingItem()
```
- **Mô tả**: Lấy danh sách thông tin vật phẩm trị thương trong kho đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<HealingItem>`: danh sách vật phẩm trị thương

### **5. getArmor**
```java
Armor getArmor()
```
- **Mô tả**: Lấy danh sách thông tin trang bị trong kho đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `Armor`: thông tin trang bị
 
# **Element**
# **Weapon**
# **Player**