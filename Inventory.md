- **Package**: `jsclub.codefest.sdk.model`

- **Mô tả**: Class chứa các method sử dụng để người chơi lấy, cập nhật thông tin của map.

### **1. Constructor**
```java
Inventory()
```
- **Mô tả**: Inventory(): Khởi tạo kho đồ với vũ khí cận chiến mặc định là `HAND`.
- **Tham số**: không có
- **Trả về**: không có
```java
Inventory(List<ItemData> items)
```
- **Mô tả**: Inventory():  Khởi tạo kho đồ từ danh sách vật phẩm ban đầu. Tự động phân loại và thêm các vật phẩm tương ứng.
- **Tham số**: `items` – danh sách các vật phẩm kiểu `ItemData`
- **Trả về**: không có

### **2. getGun / getMelee**
```java
Weapon getGun()
```
- **Mô tả**: Lấy thông tin vũ khí súng hiện tại của người chơi.
- **Tham số**: không có
- **Trả về**: không có
```java
Weapon getMelee()
```
- **Mô tả**: Lấy thông tin vũ khí cận chiến hiện tại.
- **Tham số**: không có
- **Trả về**: không có

### **3. getThrowable**
```java
Weapon getThrowable()
```
- **Mô tả**: Lấy thông tin vũ khí dạng ném `throwable` trong kho đồ.
- **Tham số**: không có
- **Trả về**: không có

### **4. getSpecial**
```java
Weapon getSpecial()
```
- **Mô tả**: Lấy thông tin vũ khí dạng đặc biệt `special` trong kho đồ.
- **Tham số**: không có
- **Trả về**: không có

### **5. getListHealingItem**
```java
List<HealingItem> getListHealingItem()
```
- **Mô tả**: Lấy danh sách thông tin vật phẩm trị thương `healingItem` trong kho đồ.
- **Tham số**: không có
- **Trả về**: không có

### **6. getHelmet**
```java
Helmet getHelmet()
```java
Helmet getHelmet()
```
- **Mô tả**: Lấy thông tin trang bị (`helmet`) trong kho đồ.
- **Tham số**: không có
- **Trả về**: không có

### **6. getArmor**
```java
Armor getArmor()
```
- **Mô tả**: Lấy thông tin trang bị (`armor`) trong kho đồ.
- **Tham số**: không có
- **Trả về**: không có
