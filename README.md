# 贪吃蛇 · Vibe Coding 作品

一个单文件、零依赖的贪吃蛇小游戏。

## 本地打开

直接双击 `index.html`，或拖进 Chrome / Edge / Safari。

## 上传到 GitHub Pages

1. 新建一个 GitHub 仓库（例如 `snake-vibe-coding`）。
2. 把本文件夹里的 `index.html` 和 `.nojekyll` 上传到仓库根目录。
3. 打开仓库的 `Settings` → `Pages`。
4. `Build and deployment` 选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，保存。
5. 等 1–2 分钟，访问：

   `https://<你的用户名>.github.io/<仓库名>/`

   例如：`https://yourname.github.io/snake-vibe-coding/`

## 说明

- 不需要安装、不需要服务器、不需要构建。
- 没有外部字体、图片或 JS 依赖，断网也能玩。
- 支持键盘方向键 / WASD、触屏滑动、屏幕方向键。
- 空格暂停，R 重开，M 切换渲染模式。

## 文件

- `index.html`：游戏本体
- `.nojekyll`：告诉 GitHub Pages 不要用 Jekyll 处理静态文件
