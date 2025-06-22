<---[Home](https://github.com/fu-js/j-surviv-SDK/wiki/Codefest-2024-‐-SDK)

Tài liệu này mô tả các bước cài đặt game & chạy SDK để kết nối.

## Bước 1: Set up phần mềm
- Download Intellij Community: [Download Intellij](https://www.jetbrains.com/idea/download/?section=windows)

![Screenshot 2024-08-23 112420](https://github.com/user-attachments/assets/c8d12d4e-854b-41ad-bea3-a067b98ada6d)

- Download file Codefest.jar (là một file java chứa các thư viện có sẵn để hỗ trợ cho người chơi code) : [Download Jar](https://github.com/fu-js/j-surviv-SDK/releases/tag/v1.7)
## Bước 2: Tạo Project
- Mở Intellij vừa dược tải về, chọn New Project

![image](https://github.com/user-attachments/assets/af37d58c-d1b6-4138-a36b-d091d4d0e021)
- Đặt tên cho Project và bấm nút **Create**, lưu ý hãy chọn phiên bản JDK từ 20 trở lên

![image](https://github.com/user-attachments/assets/396d064d-f362-456e-9358-5f7b4a42e2a5)
- Khi này bạn sẽ được giao diện của Project 

![image](https://github.com/user-attachments/assets/5338b094-c5b4-4d92-abb3-fd42019c87d2)
## Bước 3: Import file jar
- Ở góc trên bên trái màn hình chọn **Menu** sau đó chọn mục **Project Structure**

![Screenshot 2024-08-23 115123](https://github.com/user-attachments/assets/33e13e0f-5548-4ce8-95ad-0f4c81ebcd7f)
- Nếu không thấy bạn có thể chọn **Setting** ở góc trên phải màn hình và chọn **Project Structure**

![Screenshot 2024-08-23 120831](https://github.com/user-attachments/assets/ef8447e9-3c47-4842-9b4d-5a122f73a96c)
- Cửa sổ mới sẽ mở ra, sau đó bạn chọn mục **Modules** -> **Dependencies**

![image](https://github.com/user-attachments/assets/e67e029c-e6e7-4e2a-bd6a-cb3905540bf6)
- Chọn dấu **+** ở trên chữ **Exp…** và chọn **JARs or Directories**

![Screenshot 2024-08-23 121348](https://github.com/user-attachments/assets/f093332b-6eea-42ba-89b9-54a900e2bde3)
- Chọn file **CodeFest.jar** bạn vừa tải về trong folder Downloads sau đó chọn **OK**

![Screenshot 2024-08-23 121601](https://github.com/user-attachments/assets/1f508f11-3ce1-4702-b0a8-7ae1af35ce28)
- Sau đó bạn sẽ thêm được file jar vào trong project, bạn chọn **Apply** sau đó **OK**

![Screenshot 2024-08-23 121714](https://github.com/user-attachments/assets/58fd0638-4480-4331-8b9e-2bfc51b727b9)
- Khi này bạn đã thêm file jar thành công

![Screenshot 2024-08-23 121840](https://github.com/user-attachments/assets/f9b8a629-3dfc-4f94-9c8c-3e6b720fc903)
## Bước 4: Connect server
- Copy đoạn code sau paste vào file Main.java trong Project của bạn

```java
package jsclub.codefest.sdk;


import io.socket.emitter.Emitter;
import jsclub.codefest.sdk.model.GameMap;

import java.io.IOException;

public class Main {
    private static final String SERVER_URL = "https://cf-server.jsclub.dev";
    private static final String GAME_ID = "";
    private static final String PLAYER_NAME = "";
    private static final String SECRET_KEY = "";


    public static void main(String[] args) throws IOException {
        Hero hero = new Hero(GAME_ID, PLAYER_NAME, SECRET_KEY);

        Emitter.Listener onMapUpdate = new Emitter.Listener() {
            @Override
            public void call(Object... args) {

                GameMap gameMap = hero.getGameMap();
                gameMap.updateOnUpdateMap(args[0]);
                
            }
        };

        hero.setOnMapUpdate(onMapUpdate);
        hero.start(SERVER_URL);
    }
}
```

- Sau đó mở game lên, giao diện của game sẽ như này

![image](https://github.com/user-attachments/assets/85efc145-b836-4a1a-8997-a575222ba771)


- Lúc này trên màn hình sẽ có game ID, lúc này là 189926
Sau đó bạn sẽ nhập game id vào code trong file main của bạn

```
private static final String GAME_ID = "189926"; 
```

- Bộ phận kĩ thuật sẽ cung cấp cho các đội chơi SECRET_KEY cho từng con bot, bạn nhập vào phần tương ứng trong code

```
    private static final String SECRET_KEY = "sk-Yu2qic6FRMi5tcbq1gBURQ:Zao4Qj0IXS2son7Mhr1BKakHPpDE-WcvpDxA0rw2Ib2lA8HxXEU5H25ddwJ3-tflgukbmw3R6glzQIfZU7TF_w";
```

- Sau đó bạn run Project

![image](https://github.com/user-attachments/assets/886b0158-780a-4317-a019-3dd3bcb7eb7f)


- Project sẽ log ra connected to server, lúc này bạn đã thành công connect to server

- Lúc này trong game sẽ hiện lên người chơi với tên tương ứng trong code

![image](https://github.com/user-attachments/assets/d578a27b-0746-4ff4-9a0f-23da7f335162)

## Bước 5: Chạy thử bot

- Để chắc chắn con bot của bạn có thể thực hiện hành động trong game, mình sẽ thử cho nó đi lấy súng
- Sử dụng if-else để nó sẽ là mỗi condition(step) thực hiện một action
- Mình sử dụng thuật toán như sau, bạn copy nó và paste vào trong hàm **call** class **Main**:

```java
try {
    GameMap gameMap = hero.getGameMap();
    gameMap.updateOnUpdateMap(args[0]);
    Player player = gameMap.getCurrentPlayer();
    List<Player> otherPlayers = gameMap.getOtherPlayerInfo();
    List<Obstacle> restrictedList = gameMap.getListObstacles();
    restrictedList.addAll(gameMap.getObstaclesByTag("DESTRUCTIBLE"));
    restrictedList.addAll(gameMap.getObstaclesByTag("TRAP"));
    Node currentNode = new Node(player.getX(), player.getY());
    List<Node> restrictedNodes = new ArrayList<>();

    List<Node> otherPlayesNode = new ArrayList<>();

    for (Player p : otherPlayers) {
        otherPlayesNode.add(new Node(p.getX(), p.getY()));
    }
    for (Obstacle o : restrictedList) {
        restrictedNodes.add(new Node(o.getX(), o.getY()));
    }

    Weapon isUseGun = hero.getInventory().getGun();
    final boolean[] pickedUpGun = { isUseGun != null };

    System.out.println("inventory: " + isUseGun);
    System.out.println("is picked up: " + pickedUpGun[0]);

    if (!pickedUpGun[0]) {
        List<Weapon> gunList = gameMap.getAllGun();
        Weapon someGun = gunList.get(0);

        if (currentNode.getX() == someGun.getX() && currentNode.getY() == someGun.getY()) {
            hero.pickupItem();
            pickedUpGun[0] = true;
        } else {
            restrictedNodes.addAll(otherPlayesNode);
            hero.move(PathUtils.getShortestPath(gameMap, restrictedNodes, currentNode, someGun, false));
        }
    }

} catch (IOException e) {
    throw new RuntimeException(e);
}
```

- Lúc này toàn bộ code của bạn sẽ như này:

```java
package jsclub.codefest.sdk;

import io.socket.emitter.Emitter;
import jsclub.codefest.sdk.algorithm.PathUtils;
import jsclub.codefest.sdk.base.Node;
import jsclub.codefest.sdk.model.GameMap;
import jsclub.codefest.sdk.model.obstacles.Obstacle;
import jsclub.codefest.sdk.model.players.Player;
import jsclub.codefest.sdk.model.weapon.Weapon;

import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class Main {
    private static final String SERVER_URL = "https://cf-server.jsclub.dev";
    private static final String GAME_ID = "189926";
    private static final String PLAYER_NAME = "eZgAmE";
    private static final String SECRET_KEY = "sk-Yu2qic6FRMi5tcbq1gBURQ:Zao4Qj0IXS2son7Mhr1BKakHPpDE-WcvpDxA0rw2Ib2lA8HxXEU5H25ddwJ3-tflgukbmw3R6glzQIfZU7TF_w";

    public static void main(String[] args) throws IOException {
        Hero hero = new Hero(GAME_ID, PLAYER_NAME, SECRET_KEY);

        Emitter.Listener onMapUpdate = new Emitter.Listener() {
            @Override
            public void call(Object... args) {

                try {
                    GameMap gameMap = hero.getGameMap();
                    gameMap.updateOnUpdateMap(args[0]);
                    Player player = gameMap.getCurrentPlayer();
                    List<Player> otherPlayers = gameMap.getOtherPlayerInfo();
                    List<Obstacle> restrictedList = gameMap.getListObstacles();
                    restrictedList.addAll(gameMap.getObstaclesByTag("DESTRUCTIBLE"));
                    restrictedList.addAll(gameMap.getObstaclesByTag("TRAP"));
                    Node currentNode = new Node(player.getX(), player.getY());
                    List<Node> restrictedNodes = new ArrayList<>();

                    List<Node> otherPlayesNode = new ArrayList<>();

                    for (Player p : otherPlayers) {
                        otherPlayesNode.add(new Node(p.getX(), p.getY()));
                    }
                    for (Obstacle o : restrictedList) {
                        restrictedNodes.add(new Node(o.getX(), o.getY()));
                    }

                    Weapon isUseGun = hero.getInventory().getGun();
                    final boolean[] pickedUpGun = { isUseGun != null };

                    System.out.println("inventory: " + isUseGun);
                    System.out.println("is picked up: " + pickedUpGun[0]);

                    if (!pickedUpGun[0]) {
                        List<Weapon> gunList = gameMap.getAllGun();
                        Weapon someGun = gunList.get(0);

                        if (currentNode.getX() == someGun.getX() && currentNode.getY() == someGun.getY()) {
                            hero.pickupItem();
                            pickedUpGun[0] = true;
                        } else {
                            restrictedNodes.addAll(otherPlayesNode);
                            hero.move(PathUtils.getShortestPath(gameMap, restrictedNodes, currentNode, someGun, false));
                        }
                    }

                } catch (IOException e) {
                    throw new RuntimeException(e);
                }
            }
        };

        hero.setOnMapUpdate(onMapUpdate);
        hero.start(SERVER_URL);
    }
}

```

- Do mình vừa sửa code nên mình phải chạy lại code
- Để nhanh hơn thì mình tắt đi bật lại game, sau đó thao tác lại bước 4
- Do cần phải có nhiều hơn 1 người mới vào chơi được nên bạn chọn **Add player** sau đó chọn **Play**

- Như vậy là mình đã hoàn thành xong các hướng dẫn cần thiết để có thể chơi game

