- **Package**: `jsclub.codefest.sdk.model`

- **Mô tả**: Class chứa các method sử dụng để người chơi lấy, cập nhật thông tin của map.

## **Constructor**:
```java
public GameMap()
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
  - `Element`: trả về Element ở vị trí truyền vào

### **4. getAllGun**
```java
List<Weapon> getAllGun()
```
- **Mô tả**: Lấy thông tin tất cả `Weapon` loại `Gun` trên bản đồ.
- **Tham số**: Không có
- **Trả về**: 
  - `List<Weapon>`: trả về tất cả `Weapon` loại `Gun` trên bản đồ 