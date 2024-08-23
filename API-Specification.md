Tài liệu này liệt kê tổng quan về tất cả các class và method được sử dụng trong bộ SDK của Codefest 2024.

## Hero
**Package**: `jsclub.codefest.sdk.model`\
\
**Mô tả**: Class chứa các method sử dụng để tạo người chơi cũng như kết nối với Server thi đấu.\
\
**Constructor**: 
```
Hero(String playerID, String gameID)
```
- `playerID`: ID của người chơi.
- `gameID`: ID của game muốn Join.

\
**Methods**: 
### connectToServer
```
Boolean connectToServer(String serverUrl)
```
Kết nối người chơi đến Server.\
**Parram:**
- `serverUrl`: Url của server muốn kết nối đến. \
**Return:**
- `true`: Nếu kết nối thành công.
- `false`: Nếu kết nối thất bại.


### start
```
void start(String serverUrl)
```
Kết nối người chơi đến Server.\
**Parram:**
- `serverUrl`: Url của server muốn kết nối đến. \
**Return:**
- `none`

### getPlayerName
```
String getPlayerName()
```
Trả ra tên của người chơi\
**Parram:**
- `none` \
**Return:**
- `playerName`

### getGameID
```
String getGameID()
```
Trả ra ID của game\
**Parram:**
- `none` \
**Return:**
- `gameID`


### getGameMap()
```
GameMap getGameMap()
```
Trả ra tất cả thông tin của game\
**Parram:**
- `none` \
**Return:**
- `gameMap`