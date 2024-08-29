<---[Home](https://github.com/fu-js/j-surviv-SDK/wiki/Codefest-2024-‐-SDK)

Tài liệu này mô tả các bước cài đặt game & chạy SDK để connect.

## Bước 1: Set up phần mềm
- Download Intellij Community: [Download Intellij](https://www.jetbrains.com/idea/download/?section=windows)

![Screenshot 2024-08-23 112420](https://github.com/user-attachments/assets/c8d12d4e-854b-41ad-bea3-a067b98ada6d)

- Download file Codefest2024.jar (là một file java chứa các thư viện có sẵn để hỗ trợ cho người chơi code) : [Download Jar](https://github.com/fu-js/j-surviv-SDK/releases/tag/v1.0)
## Bước 2: Tạo Project
- Mở Intellij vừa dược tải về, chọn New Project

![Screenshot 2024-08-23 114342](https://github.com/user-attachments/assets/0235b7ab-cda2-4624-a04f-9bbee9c9e63b)
- Đặt tên cho Project và bấm nút **Create**

![Screenshot 2024-08-23 114655](https://github.com/user-attachments/assets/defec88c-b7cc-4df2-85c7-272622d56a4f)
- Khi này bạn sẽ được giao diện của Project 

![Screenshot 2024-08-23 114830](https://github.com/user-attachments/assets/d840f5db-1c03-4018-88e6-958c84c60097)
## Bước 3: Import file jar
- Ở góc trên bên trái màn hình chọn **Menu** sau đó chọn mục **Project Structure**

![Screenshot 2024-08-23 115123](https://github.com/user-attachments/assets/33e13e0f-5548-4ce8-95ad-0f4c81ebcd7f)
- Nếu không thấy bạn có thể chọn **Setting** ở góc trên phải màn hình và chọn **Project Structure**

![Screenshot 2024-08-23 120831](https://github.com/user-attachments/assets/ef8447e9-3c47-4842-9b4d-5a122f73a96c)
- Cửa sổ mới sẽ mở ra, sau đó bạn chọn mục **Modules**

![Screenshot 2024-08-23 121319](https://github.com/user-attachments/assets/54241b8d-d4d8-45eb-86e9-d383a00300f4)
- Chọn dấu **+** ở trên chữ **Exp…** và chọn **JARs or Directories**

![Screenshot 2024-08-23 121348](https://github.com/user-attachments/assets/f093332b-6eea-42ba-89b9-54a900e2bde3)
- Chọn file **CodeFest.jar** bạn vừa tải về trong folder Downloads sau đó chọn **OK**

![Screenshot 2024-08-23 121601](https://github.com/user-attachments/assets/1f508f11-3ce1-4702-b0a8-7ae1af35ce28)
- Sau đó bạn sẽ thêm được file jar vào trong project, bạn chọn **Apply **sau đó **OK**

![Screenshot 2024-08-23 121714](https://github.com/user-attachments/assets/58fd0638-4480-4331-8b9e-2bfc51b727b9)
- Khi này bạn đã thêm file jar thành công

![Screenshot 2024-08-23 121840](https://github.com/user-attachments/assets/f9b8a629-3dfc-4f94-9c8c-3e6b720fc903)
## Bước 4: Connect server
- Copy đoạn code sau paste vào file Main.java trong Project của bạn

```java
import io.socket.emitter.Emitter;
import jsclub.codefest2024.sdk.Hero;
import jsclub.codefest2024.sdk.algorithm.ShortestPath;
import jsclub.codefest2024.sdk.model.GameMap;
import jsclub.codefest2024.sdk.model.players.Player;
import jsclub.codefest2024.sdk.model.weapon.Weapon;

import java.io.IOException;


public class Main {
   private static final String SERVER_URL = "https://cf-server.jsclub.dev";
   private static final String GAME_ID = "131542";
   private static final String PLAYER_NAME = "ptd";

   public static void main(String[] args) throws IOException {
       Hero hero = new Hero(GAME_ID, PLAYER_NAME);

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

![Screenshot 2024-08-23 123044](https://github.com/user-attachments/assets/80f0238f-d7c6-410d-a0f2-0748f3592cca)
- Lúc này trên màn hình sẽ có game ID, lúc này là 131542
Sau đó bạn sẽ nhập game id vào code trong file main của bạn

```
private static final String GAME_ID = "131542"; 
```

- Sau đó bạn run Project

![Screenshot 2024-08-23 123320](https://github.com/user-attachments/assets/45c7fbed-f14d-4b5d-b288-a745a5ab83e8)
- Project sẽ log ra connected to server, lúc này bạn đã thành công connect to server

- Lúc này trong game sẽ hiện lên người chơi với tên tương ứng trong code

![Screenshot 2024-08-23 123419](https://github.com/user-attachments/assets/f893bc5b-6ba1-4964-8fbe-cad16544adfd)

## Bước 5: Chạy thử bot
- Như bạn đã biết đoạn code ở bước 4 để kết nối vào game

```java
import io.socket.emitter.Emitter;
import jsclub.codefest2024.sdk.Hero;
import jsclub.codefest2024.sdk.algorithm.ShortestPath;
import jsclub.codefest2024.sdk.model.GameMap;
import jsclub.codefest2024.sdk.model.players.Player;
import jsclub.codefest2024.sdk.model.weapon.Weapon;

import java.io.IOException;


public class Main {
   private static final String SERVER_URL = "https://cf-server.jsclub.dev";
   private static final String GAME_ID = "131542";
   private static final String PLAYER_NAME = "ptd";

   public static void main(String[] args) throws IOException {
       Hero hero = new Hero(GAME_ID, PLAYER_NAME);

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

- Để chắc chắn con bot của bạn có thể thực hiện hành động trong game, mình sẽ thử cho nó đi lấy súng
- Sử dụng if-else để nó sẽ là mỗi condition(step) thực hiện một action
- Mình sử dụng thuật toán như sau, bạn copy nó và paste vào trong hàm **call** class **Main**:

```java
Player player = gameMap.getCurrentPlayer();
List<Player> otherPlayers = gameMap.getOtherPlayerInfo();
List<Obstacle> restricedList = gameMap.getListIndestructibleObstacles();
restricedList.addAll(gameMap.getListChests());
restricedList.addAll(gameMap.getListTraps());
Node currentNode = new Node(player.getX(), player.getY());
List<Node> restrictedNodes = new ArrayList<>();

List<Node> otherPlayesNode = new ArrayList<>();

for (Player p : otherPlayers) {
    if(p.getIsAlive()){
        otherPlayesNode.add(new Node(p.getX(), p.getY()));
    }
}
for (Obstacle o : restricedList) {
    restrictedNodes.add(new Node(o.getX(), o.getY()));
}

Weapon isUseGun = hero.getInventory().getGun();
final boolean[] pickedUpGun = {isUseGun != null};

System.out.println("inventory: " + isUseGun);
System.out.println("is picked up: " + pickedUpGun[0]);
if (!pickedUpGun[0]) {
    List<Weapon> gunList = gameMap.getAllGun();
    Node nearestGun = Distance.nearestNode(currentNode, gunList);

    if (currentNode.getX() == nearestGun.getX() && currentNode.getY() == nearestGun.getY()) {
        hero.pickupItem();
        pickedUpGun[0] = true;
    } else {
        restrictedNodes.addAll(otherPlayesNode);
        hero.move(ShortestPath.getShortestPath(gameMap, restrictedNodes, currentNode, nearestGun, false));
    }
}
```

- Lúc này toàn bộ code của bạn sẽ như này:

```java
public class Main {
    private static final String SERVER_URL = "https://cf-server.jsclub.dev";
    private static final String GAME_ID = "180294";
    private static final String PLAYER_NAME = "top1";

    public static String randomMove() {
        String[] moves = {"u", "d", "l", "r"};
        return moves[(int) (Math.random() * moves.length)];
    }

    public static void main(String[] args) throws IOException {
        Hero hero = new Hero(GAME_ID, PLAYER_NAME);

        Emitter.Listener onMapUpdate = new Emitter.Listener() {
            @Override
            public void call(Object... args) {

                try {
                    GameMap gameMap = hero.getGameMap();
                    gameMap.updateOnUpdateMap(args[0]);
                    Player player = gameMap.getCurrentPlayer();
                    List<Player> otherPlayers = gameMap.getOtherPlayerInfo();
                    List<Obstacle> restricedList = gameMap.getListIndestructibleObstacles();
                    restricedList.addAll(gameMap.getListChests());
                    restricedList.addAll(gameMap.getListTraps());
                    Node currentNode = new Node(player.getX(), player.getY());
                    List<Node> restrictedNodes = new ArrayList<>();

                    List<Node> otherPlayesNode = new ArrayList<>();

                    for (Player p : otherPlayers) {
                        if(p.getIsAlive()){
                            otherPlayesNode.add(new Node(p.getX(), p.getY()));
                        }
                    }
                    for (Obstacle o : restricedList) {
                        restrictedNodes.add(new Node(o.getX(), o.getY()));
                    }

                    Weapon isUseGun = hero.getInventory().getGun();
                    final boolean[] pickedUpGun = {isUseGun != null};

                    System.out.println("inventory: " + isUseGun);
                    System.out.println("is picked up: " + pickedUpGun[0]);
                    if (!pickedUpGun[0]) {
                        List<Weapon> gunList = gameMap.getAllGun();
                        Node nearestGun = Distance.nearestNode(currentNode, gunList);

                        if (currentNode.getX() == nearestGun.getX() && currentNode.getY() == nearestGun.getY()) {
                            hero.pickupItem();
                            pickedUpGun[0] = true;
                        } else {
                            restrictedNodes.addAll(otherPlayesNode);
                            hero.move(ShortestPath.getShortestPath(gameMap, restrictedNodes, currentNode, nearestGun, false));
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

