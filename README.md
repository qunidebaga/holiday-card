# Holiday Card

圣诞 3D 贺卡（OpenGL/three.js 渲染 hand-painted 明信片）。

- 在线预览（doubao）：https://4m3mvnergjhbu.doubao.link/app/app_17mm7csw9pf
- 本站：https://qunidebaga.github.io/holiday-card/

个性化：在链接后加参数 `?to=名字&msg=祝福语&sign=署名`。

## 发布

`.github/workflows/deploy.yml` 每次 push 到 main 会：

1. 从 doubao 线上版本抓取 `index.html` 与 5 张素材（`card-color.jpg` / `card-normal.jpg` / `card-metal.png` / `card-rough.png` / `stamp.jpg`）到 `site/`；
2. 有新文件就提交回仓库；
3. 用 GitHub Pages 发布 `site/`。

如果 workflow 在 `configure-pages` 失败，说明仓库还没开启 Pages：Settings → Pages → Source 选 **GitHub Actions**。

## 素材

原始模型 `Holiday_Card.obj`（92 面）+ 4K PBR 贴图，已压到 2048/1024 供网页加载。
