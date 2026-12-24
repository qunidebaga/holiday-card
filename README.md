# Holiday Card · 3D 贺卡预览

圣诞贺卡的 WebGL 交互预览：OBJ 网格 + 全套 PBR 贴图（Color / Normal / Metalness / Roughness），基于 three.js。

- 拖拽旋转（带惯性）、滚轮 / 双指缩放、松手自动旋转
- 「正面视角 / 背面视角」一键切换
- 桌面与手机竖屏自适应

## 本地预览

```bash
python -m http.server 8080
# 打开 http://localhost:8080/
```

## 部署

推送到 `main` 后，`.github/workflows/deploy.yml` 会自动发布到 GitHub Pages。
首次运行时 CI 会从已发布版本抓取 4 张贴图并提交回仓库（`site/assets/`），之后仓库自带全部资源，不再依赖外部链接。

## 资源说明

- 贴图已从 4096² 压缩到 2048²（颜色 / 法线）与 1024²（金属度 / 粗糙度），总体积约 0.95 MB
- 模型为单 mesh、92 三角面，尺寸 274 × 200 × 24.5 mm
