# 複製並理解chatgtp
```py
# 迷宮地圖
maze = [
    [1, 1, 1, 1, 1, 1, 1],
    [1, 0, 0, 0, 0, 0, 1],
    [1, 1, 1, 0, 1, 1, 1],
    [1, 1, 1, 0, 1, 1, 1],
    [1, 0, 0, 0, 0, 0, 1],
    [1, 1, 1, 1, 1, 1, 1]
]

# 起點和終點座標
start = (1, 1)
end = (4, 5)

# 記錄老鼠路徑的列表
path = []

# 定義老鼠移動的函數
def move(x, y):
    # 檢查是否到達終點
    if (x, y) == end:
        path.append((x, y))
        return True
    
    # 檢查是否走出迷宮範圍或遇到牆壁
    if x < 0 or x >= len(maze) or y < 0 or y >= len(maze[0]) or maze[x][y] == 1:
        return False
    
    # 標記當前位置已經訪問過
    maze[x][y] = 2
    
    # 將當前位置加入路徑
    path.append((x, y))
    
    # 嘗試上、下、左、右四個方向移動
    if move(x-1, y) or move(x+1, y) or move(x, y-1) or move(x, y+1):
        return True
    
    # 如果四個方向都無法到達終點，則將當前位置從路徑中移除
    path.pop()
    return False

# 執行老鼠移動的函數
move(start[0], start[1])

# 印出迷宮路徑
for row in maze:
    print(row)

# 印出老鼠走過的路徑
print("老鼠走過的路徑：")
for pos in path:
    print(pos)
```
## 結果
```
[1, 1, 1, 1, 1, 1, 1]
[1, 2, 2, 2, 2, 2, 1]
[1, 1, 1, 2, 1, 1, 1]
[1, 2, 2, 2, 2, 2, 1]
[1, 1, 1, 1, 1, 1, 1]
```
