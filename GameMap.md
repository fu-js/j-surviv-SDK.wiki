- **Package**: `jsclub.codefest.sdk.model`

- **Mô tả**: Class chứa các method sử dụng để tạo người chơi cũng như kết nối với Server thi đấu.

## **Constructor**:
```java
Hero(String playerID, String gameID)
```
- **playerID**: ID của người chơi.
- **gameID**: ID của game muốn tham gia.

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