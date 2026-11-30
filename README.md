# 🎄 Grand Luxury Tree v17.6.5

抖音上很火的那棵「手势控制 3D 粒子圣诞树」——哑光绿 + 金属金 + 圣诞红，照片云、飘雪、烟花、BGM、手势识别，一个页面全都有。

本仓库把原版单文件做成了可以直接部署到 **GitHub Pages** 的静态站点：

- 所有依赖（Three.js / MediaPipe / 字体 / 手部识别模型）都已**本地化到 `vendor/`**，不走 CDN，国内网络也能秒开；
- 保留桌面端 + 手机端自适应布局，手机直接开网址就能玩；
- 推送到 `main` 分支即自动发布（GitHub Pages 分支部署）。

## 🔗 在线体验

https://aa1548425293.github.io/christmas-tree/

![预览](preview-desktop.png)

## 🖼️ 加自己的照片

照片有两种加法：

**1. 临时看（只有你自己浏览器里能看到）**

打开页面 → 左侧「资源管理」→「上传照片」→ 选图。照片存在浏览器 IndexedDB 里，换设备或别人打开链接都看不到。

**2. 永久加（所有人打开链接都能看到）**

把图片放进仓库的 `photos/` 目录，按 `1.jpg`、`2.jpg`、`3.jpg` 连续命名（或写 `photos/manifest.json` 清单），刷新页面就会自动挂到树上。详见 [photos/README.md](photos/README.md)。

```bash
# 本地加好照片后推送，网站 1 分钟后自动更新
git add photos && git commit -m "add photos" && git push
```

也可以在 GitHub 网页里进 `photos/` 目录 → Add file → Upload files 直接传。

## ✨ 功能

| 模块 | 说明 |
| --- | --- |
| 🌲 聚合态 | 所有装饰收拢成圣诞树圆锥体（初始状态） |
| ✨ 散开态 | 元素在空间中漂浮散落，形成星空效果 |
| 🖼️ 照片态 | 点「抓取照片」选中并放大一张照片，背景保持散开 |
| ❄️ 飘雪 | 全屏雪花粒子，数量 / 大小 / 速度可调 |
| 🎆 烟花 | 流程结尾的粒子烟花 |
| 🎵 BGM | 支持上传自己的背景音乐，可调音量 |
| ✍️ 祝福语 | 两行文案自定义，5 种字体风格、字号、颜色可换 |
| ✋ 手势 | 握拳 = 聚合，张开五指 = 散开，捏合 = 抓照片；没摄像头也能用鼠标 / 触控 |

## 🎮 操作

**键盘（桌面）**

- `空格` 聚合 / `Z` 散开 / `X` 抓取照片
- `↑ ↓ ← →` 旋转视角
- `H` 隐藏 / 显示全部界面（沉浸式）
- 拖动画面 = 旋转，滚轮 = 缩放

**手机**：单指拖动旋转，双指捏合缩放；底部工具条切换 聚合 / 散开 / 抓图 / 镜头 / 设置。

**手势（需授权摄像头）**：握拳、张开手掌、指尖捏合。摄像头需要安全上下文（`https://` 或 `localhost`），GitHub Pages 自带 HTTPS。

## 🚀 本地运行

ES Module + 本地模型文件不能直接双击 `file://` 打开，需要起一个静态服务器：

```bash
python3 -m http.server 8123
# 打开 http://127.0.0.1:8123/index.html
```

或者任意静态服务器（VS Code Live Server、`npx serve` 等）。

## 🌐 部署到 GitHub Pages

### 方式一：命令行（推荐）

```bash
git init
git add .
git commit -m "🎄 Christmas tree v17.6.5"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree-v17.6.git
git push -u origin main
```

然后在仓库 **Settings → Pages** 里把 **Source** 选成 **Deploy from a branch**，分支 `main`、目录 `/ (root)`，保存，等一两分钟即可访问：

```text
https://<你的用户名>.github.io/christmas-tree-v17.6/
```

### 方式二：网页上传

1. GitHub 新建公开仓库，名字随意（例如 `christmas-tree`）；
2. 把本目录里的所有文件（含 `vendor`、`.nojekyll`）拖进网页上传；
3. Settings → Pages → Source 选 **Deploy from a branch**，分支 `main`、目录 `/ (root)`，保存；
4. 一两分钟后访问 `https://<你的用户名>.github.io/<仓库名>/`。

> 仓库根目录的 `.nojekyll` 不要删，否则 `vendor/` 下以 `_` 开头的文件可能被 Jekyll 忽略。

## 📁 目录结构

```text
.
├── index.html                 # 单文件应用（已改为本地依赖）
├── vendor/
│   ├── three/                 # three@0.160.0 + 用到的 addons
│   ├── mediapipe/             # tasks-vision@0.10.3、wasm、手部模型
│   └── fonts/                 # Cinzel / Great Vibes / Monoton / Abril Fatface …
├── .nojekyll
├── LICENSE                    # Apache-2.0
└── NOTICE                     # 原作者与来源说明
```

## 🙏 版权与致谢

- 原版作者：国内某厂 AI 产品经理，代码由 **Gemini 3** 生成，原仓库
  [echoezy9527/christmas-tree-generated-by-gemini-3](https://github.com/echoezy9527/christmas-tree-generated-by-gemini-3)（Apache-2.0）。
- v17.6 版本整理（飞书文档抓取、换行修复、手机适配、照片色彩修复）：
  [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)。
- 本仓库仅做**依赖本地化**与 GitHub Pages 部署整理，遵循 Apache-2.0，保留原作者署名。
  个人使用、二创、分享请注明原作者，商业使用请联系原作者。
