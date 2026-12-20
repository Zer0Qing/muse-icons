# Mulin Icons

为 [Mulin](https://github.com/Zer0Qing/Mulin) 设计的自有图标系统（rounded-geometric outline set）。

**24dp 栅格 · 1.7dp 圆头笔触 · 几何优先 · `currentColor` 自适应深浅主题**

> 状态：**179 个图标**。覆盖 Mulin 在用的图标语义，后续随新功能增量补充。

## 预览

在线预览：<https://zer0qing.github.io/muse-icons/>（GitHub Pages）

或本地直接打开 [`docs/index.html`](docs/index.html)（深浅双色预览全部图标）。

## 使用

直接取 [`icons/`](icons) 下的 SVG 文件，任意框架可用：

```html
<img src="icons/search.svg" width="24" height="24" alt="search">
```

颜色随 `currentColor`，在深浅主题中自动适配（可通过 CSS `color` 或 SVG `stroke` 覆盖）。

## 设计规范

| 项目 | 规格 |
| --- | --- |
| 网格 | 24 × 24，内容安全区 ≥ 2dp |
| 笔触 | 1.7dp，圆头端点与圆角连接（round cap / join） |
| 造型 | 几何优先：正圆、圆角矩形、45° 线；曲线克制 |
| 颜色 | `currentColor`，随主题自动着色 |
| 风格 | 线性（outline），无填充 |

## 目录结构

```
icons/        生成的 SVG（一图一文件）
icons.json    图标数据（唯一数据源）
docs/         预览页（深浅双色，GitHub Pages 指向此处）
scripts/      构建脚本
```

## 构建

```bash
python scripts/build.py
```

从 `icons.json` 重新生成 `icons/*.svg` 与 `docs/index.html`，核对差异和深浅预览。不要手改生成物。

同步 Android 时，运行 `python scripts/to-vector.py --out <drawable目录>` 和 `python scripts/to-compose.py --out <MuseIcons.kt路径>`。核实输出目标再写入，资源名不用连字符。分别复核两仓差异，在消费端实编并检查实际控件与无障碍名称。

## 路线图

- [x] 第一批：核心图标（18）
- [x] 第二批：高频图标（49）
- [x] 第三批：工具 / 渠道 / 状态 / 品牌 / 长尾（104），后续增补至 179 个
- [x] Compose ImageVector 生成器（Android）
- [ ] 图标字体（可选）
- [ ] 接入 Mulin：替换现有 Material / Tabler 引用

## License

[MIT](LICENSE) © 2026 Zer0Qing
