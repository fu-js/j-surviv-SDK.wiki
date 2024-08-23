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
Boolean connectToServer(String serverUrl)
```
- **Mô tả**: Khởi tạo map.
- **Tham số**:
  - `Object arg`: URL của server muốn kết nối đến.
- **Trả về**:
  - Không