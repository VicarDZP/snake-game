# 🐍 贪吃蛇 Snake Game

一个单文件网页版贪吃蛇游戏，纯 HTML + CSS + JavaScript，无需任何依赖，打开 `index.html` 就能玩。

## 玩法

- **键盘**：方向键 / WASD 控制方向，空格暂停 / 继续
- **手机**：滑动屏幕，或点屏幕下方的方向按钮
- 吃掉 🍎 得 10 分，蛇身变长、速度逐渐变快
- 撞墙或咬到自己游戏结束
- 最高分保存在浏览器本地（localStorage）

## 特性

- 20×20 棋盘，渐变蛇身 + 蛇头眼睛
- 吃苹果自动加速（最快 70ms/步）
- 响应式布局，桌面和手机都能玩
- 零依赖，单文件部署

## 本地运行

直接用浏览器打开 `index.html`，或起一个静态服务器：

```bash
python3 -m http.server 8000
# 然后访问 http://localhost:8000
```

## 部署到 GitHub Pages

仓库 Settings → Pages → Source 选择 `main` 分支根目录，保存后即可通过
`https://<你的用户名>.github.io/<仓库名>/` 在线游玩。

## License

MIT
