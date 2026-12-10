# 航拍测绘实践作品集

个人航测项目的作品集单页，纯静态，无构建依赖。

## 结构

```
index.html          单页，含全部样式（无外部 CDN 依赖）
assets/
  p1_*.jpg / .mp4   项目 01 的视频与图片
  m0*_*.jpg         方法章节的过程截图
  report_p*.png     质量报告页面渲染
```

## 本地预览

```bash
python3 -m http.server 8000
# 打开 http://127.0.0.1:8000
```

## 新增项目

1. 在 `assets/` 放入素材（视频压到 720p、单张图控制在 500KB 以内）
2. 复制 `index.html` 里 `<section id="p1">` 整段，改 `id="p2"`、标题、参数、难点三段
3. 更新「项目索引」表格对应行：状态改为「已发布」，补名称/面积/GSD
4. 顶部 `stats` 里「已发布」计数 +1

## 部署

GitHub Pages：仓库 Settings → Pages → Source 选 `main` / `(root)`。

## 说明

页面所有参数与精度数据来自现场飞行记录与 ODX 质量报告；
精度指标以相机 GPS 为参考，非地面检查点，页面已作口径说明。
