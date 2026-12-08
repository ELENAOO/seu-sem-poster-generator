# 湖畔问道 · 学术论坛海报生成器（东南大学经济管理学院）

离线本地网页版学术讲座海报生成工具，支持 **风华论坛 / 兴竹论坛 / 鼎新论坛** 及 **自定义系列/峰会**，一次填写信息即可同步生成高清 **竖版（9:16）** 与 **横版（16:9）** 海报。

---

## 一、项目文件结构

```text
.
├── 湖畔问道海报生成器.html          # 单页主程序（双击直接用浏览器打开，完全离线）
├── template_assets/
│   ├── assets.js                   # 无损提取的高清无字底图（3543×6299 / 6299×3543）与透明系列标识
│   └── demo_photos.js              # 内置演示嘉宾头像（仅用于演示范例预览）
├── .gitignore                      # 已排除本地 6 张原始参考大图，保持仓库轻量（约 5 MB）
└── README.md
```

---

## 二、在办公室电脑快速获取与使用

### 方式 1：Git 克隆（推荐，方便后续同步修改）
```bash
git clone https://github.com/ELENAOO/seu-sem-poster-generator.git
```

### 方式 2：直接下载压缩包
在 GitHub 仓库页面点击右上角 `Code` → `Download ZIP`，解压后保持 `湖畔问道海报生成器.html` 与 `template_assets/` 在同一目录下，双击打开 HTML 即可运行。

---

## 三、核心功能概览

- **三大原版系列**：内置无损提取并统一尺寸基线的 `风华论坛`、`兴竹论坛`、`鼎新论坛` 原版书法标题；
- **自定义 / 峰会扩展**：支持保留「经管圆标 + 湖畔问道 ·」前缀自定义名称，或直接上传透明背景 PNG 标题图；
- **智能排版引擎**：
  - 自动识别中/英文（中文自动首行缩进两字 + 避头尾禁则 + 中英混排微间距；英文自动单词边界换行 + 断行防拉伸）；
  - 标题自动平衡断行、可选“点评人”自动显隐、简介字号与卡片高度根据字数自动适配不溢出；
  - 嘉宾照片支持拖拽构图与滚轮缩放；
- **导入与复用**：支持「智能粘贴讲座通知一键解析填入」以及「JSON 配置保存/导入」；
- **双规格导出**：
  - **公众号高清（日常推荐）**：竖版 `1800×3200`、横版 `2560×1440`；
  - **原尺寸喷绘 / 大屏（保留）**：竖版 `3543×6299`、横版 `6299×3543`，JPG 自动写入 `100 DPI`（90×160cm / 160×90cm）物理打印尺寸元数据。

---

## 四、与其他本地 HTML 合并（二合一整合说明）

后续在办公室电脑上将本工具与另一份本地 HTML 合并为二合一应用时，可参考以下接口与架构说明：

1. **资源加载（支持纯 `file://` 离线无跨域限制）**
   - 底图与标识全部通过 `template_assets/assets.js` 挂载到 `window.POSTER_ASSETS`，可直接被 Canvas 绘制且不会触发浏览器 `file://` 跨域污染（`canvas.toBlob` / `toDataURL` 均可直接使用）。
   - 若另一个 HTML 也在同目录下，建议保留 `template_assets/` 相对路径并在主入口中引入：
     ```html
     <script src="template_assets/assets.js"></script>
     <script src="template_assets/demo_photos.js"></script>
     ```

2. **两种推荐的二合一整合方式**
   - **轻量零冲突方案（推荐）**：外层做一个统一导航栏（Tab 切换），用两个全屏 `<iframe>` 分别承载两个本地 HTML，通过 `window.postMessage` 或共享表单数据互相传参（CSS 与 JS 完全隔离、零样式冲突）。
   - **深度单页融合方案**：如果两个工具需要共用同一份讲座信息表单（例如一份数据同时生成公众号推文排版 + 竖/横版海报），可直接复用本页中的核心渲染模块：
     - `window.__POSTER_API__.setState(patch)`：传入 `{ series, title, speakerName, speakerOrg, host, discussant, time, location, bio, abstract }` 即可联动刷新海报；
     - `window.__POSTER_API__.renderToDataUrl(orientation, width, height)`：直接获取竖版/横版高清图片 DataURL，便于插入推文编辑器或统一导出；
     - 核心排版/渲染函数位于 `湖畔问道海报生成器.html` 内：`layoutParagraphs`、`renderPortrait`、`renderLandscape`、`parseSmartNotice`、`injectJpegDPI`。
