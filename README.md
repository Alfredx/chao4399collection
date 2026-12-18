# chao4399collection

浏览器小游戏合集。每款游戏都是一个独立的 HTML 文件，静态托管即可运行。

| 游戏 | 路径 |
|---|---|
| 织径者 Pathweaver（HD-2D 迷宫塔防） | `games/pathweaver/` |
| 她听见风 She Hears the Wind（无字双人旅程） | `games/hearwind/` |
| 流光琴键 Keyfall Duo（钢琴音游） | `games/keyfall/` |
| 雾海舰影 Fog of Fleets（实时海战） | `games/fogfleets/` |

首页 `index.html` 是游戏选择页。

## 新增游戏

1. 新建 `games/<id>/`，放入 `index.html` 和封面 `cover.webp`（960×600）。
2. 在首页 `index.html` 的 `GAMES` 数组里加一条。
