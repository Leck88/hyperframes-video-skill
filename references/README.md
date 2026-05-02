# HyperFrames Video Skill

[English](README.md) | 中文

---

## 📖 简介

这是一个基于 **HeyGen HyperFrames** 框架的 CodeBuddy AI 助手技能（Skill），专门用于创建 AI 驱动的 HTML 视频合成作品。

> **核心理念**: Write HTML, Render video
> **框架来源**: [HeyGen HyperFrames](https://github.com/heygen-com/hyperframes)

### ✨ 核心特性

| 特性 | 说明 |
|------|------|
| 🌐 **HTML 原生** | 使用标准 HTML + data-* 属性定义视频轨道 |
| 🤖 **AI 优先** | 专为 AI Agent 设计，原生理解 HTML 语法 |
| 🎯 **确定性渲染** | 相同输入 = 相同输出，适合自动化流水线 |
| 🎬 **多轨道支持** | 视频、图片、音频分层叠加混合 |
| ✨ **动画支持** | GSAP、Lottie、CSS、Three.js 帧适配器 |
| 📱 **多尺寸支持** | 横屏(16:9)、竖屏(9:16)、方屏(1:1) |
| 🎨 **预置模板** | 产品宣传、社交媒体等常用模板 |

---

## 🚀 快速开始

### 环境要求

| 组件 | 最低版本 | 说明 |
|------|----------|------|
| Node.js | >= 22 | 用于运行 HyperFrames CLI |
| FFmpeg | 最新稳定版 | 用于视频编码和解码 |
| CodeBuddy | 最新版本 | AI 编程助手 |

### 安装 FFmpeg

**Windows:**
```powershell
winget install ffmpeg
```

**macOS:**
```bash
brew install ffmpeg
```

**Linux:**
```bash
sudo apt install ffmpeg
```

---

## 📦 Skill 安装

复制到 CodeBuddy skills 目录：

```
~/.codebuddy/skills/hyperframes-video/
├── SKILL.md
└── references/
    ├── README.md
    ├── hyperframes-guide.md
    └── templates/
        ├── product-promo-template.html
        └── social-media-template.html
```

---

## 🎬 使用指南

```bash
# 1. 初始化项目
npx hyperframes init my-video
cd my-video

# 2. 预览视频
npx hyperframes preview

# 3. 渲染视频
npx hyperframes render
```

---

## 📝 HTML 语法

### 基础结构

```html
<div id="stage" data-composition-id="my-video" data-width="1920" data-height="1080">

  <video data-start="0" data-duration="10" data-track-index="0" src="bg.mp4" muted playsinline></video>

  <img data-start="1" data-duration="5" data-track-index="1" src="logo.png"
       style="position: absolute; left: 50px; top: 50px; width: 200px;" />

  <div data-start="2" data-duration="3" data-track-index="2"
       style="position: absolute; font-size: 48px; color: white;">标题文字</div>

  <audio data-start="0" data-duration="10" data-track-index="99" data-volume="0.5" src="bgm.mp3"></audio>
</div>
```

### 核心属性

| 属性 | 必填 | 说明 |
|------|------|------|
| `data-composition-id` | ✅ | 作品唯一标识 |
| `data-start` | ✅ | 开始时间（秒） |
| `data-duration` | ✅ | 持续时长（秒） |
| `data-track-index` | ✅ | 轨道层级（0=最底层） |
| `data-width/height` | ✅ | 画布尺寸 |

---

## ✨ GSAP 动画

### 引入库

```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js"></script>
```

### 常用动画

```javascript
// 淡入
gsap.from('#element', { duration: 0.5, opacity: 0 });

// 滑入
gsap.from('#element', { duration: 1, x: -200, opacity: 0, ease: 'power3.out' });

// 弹性缩放
gsap.from('#element', { duration: 0.8, scale: 0, ease: 'back.out(1.7)' });

// 时间线动画
const tl = gsap.timeline();
tl.to('#logo', { duration: 1, opacity: 1 })
  .from('#title', { duration: 0.5, y: 50, opacity: 0 }, '-=0.3')
  .from('#desc', { duration: 0.5, opacity: 0 });
```

### 常用缓动函数

| 函数 | 效果 |
|------|------|
| `power1.out` | 慢入快出 |
| `back.out(1.7)` | 弹性回弹 |
| `bounce.out` | 弹跳效果 |
| `elastic.out` | 弹簧效果 |

---

## 🎨 预置模板

### 产品宣传视频 (RTX 4080 SUPER)

- **尺寸**: 1920x1080 (16:9 横屏)
- **时长**: 15 秒
- **用途**: 电商产品展示、科技产品宣传

模板路径: `references/templates/product-promo-template.html`

### 社交媒体短视频

- **尺寸**: 1080x1920 (9:16 竖屏)
- **时长**: 15 秒
- **用途**: 抖音、快手、小红书、Instagram Stories

模板路径: `references/templates/social-media-template.html`

---

## 🛠️ 命令速查

| 命令 | 说明 |
|------|------|
| `npx hyperframes init <name>` | 初始化新项目 |
| `npx hyperframes preview` | 启动预览服务器 |
| `npx hyperframes render` | 渲染当前合成作品 |
| `npx hyperframes add <component>` | 添加组件 |

---

## 📁 模板目录结构

```
hyperframes-video/
├── SKILL.md
├── README.md
├── LICENSE
└── references/
    ├── README.md
    ├── hyperframes-guide.md
    └── templates/
        ├── product-promo-template.html    # 产品宣传模板
        └── social-media-template.html     # 社交媒体模板
```

---

## ❓ 常见问题

### Q: 渲染时提示 FFmpeg not found？

确保 FFmpeg 已正确安装：
```bash
ffmpeg -version
```

### Q: 如何制作竖屏视频？

设置 `data-width="1080"` `data-height="1920"`

### Q: 动画不生效？

检查：
1. GSAP 库是否正确引入
2. 元素 ID 是否正确
3. 脚本是否在 DOM 加载后执行

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

## 📄 许可证

Apache License 2.0

---

## 🔗 相关链接

- [HyperFrames 官方文档](https://hyperframes.heygen.com)
- [HeyGen HyperFrames GitHub](https://github.com/heygen-com/hyperframes)
- [CodeBuddy 官网](https://codebuddy.ai)
- [GSAP 动画库](https://greensock.com/gsap/)

---

*最后更新：2026年5月*