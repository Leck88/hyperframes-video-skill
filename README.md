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
# 方式一：使用 winget（推荐）
winget install ffmpeg

# 方式二：手动下载
# 访问 https://ffmpeg.org/download.html#windows
```

**macOS:**
```bash
brew install ffmpeg
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install ffmpeg
```

### 验证安装

```bash
# 检查 Node.js 版本
node --version  # 需要 >= 22.0.0

# 检查 FFmpeg 安装
ffmpeg -version
```

---

## 📦 Skill 安装

### 方式一：导入 ZIP 包

1. 下载本仓库的 `hyperframes-video.zip`
2. 在 CodeBuddy 中导入 Skill

### 方式二：手动安装

将 `hyperframes-video` 文件夹复制到 CodeBuddy 的 skills 目录：

```
~/.codebuddy/skills/
└── hyperframes-video/
    ├── SKILL.md
    └── references/
        └── hyperframes-guide.md
```

---

## 🎬 使用指南

### 1. 初始化项目

在终端中运行以下命令创建新项目：

```bash
npx hyperframes init my-video
cd my-video
```

项目结构：

```
my-video/
├── src/
│   ├── compositions/      # HTML 合成作品存放目录
│   ├── assets/             # 媒体资源文件
│   └── styles/             # CSS 样式文件
├── dist/                   # 渲染输出目录
├── package.json
└── hyperframes.config.js   # 配置文件
```

### 2. 预览视频

启动浏览器实时预览（支持热重载）：

```bash
npx hyperframes preview
```

预览服务器默认运行在 `http://localhost:3000`

### 3. 渲染视频

将 HTML 合成作品渲染为 MP4 视频：

```bash
npx hyperframes render
```

输出文件保存在 `dist/` 目录。

---

## 📝 HTML 语法详解

### 基础结构

每个 HyperFrames 项目由一个 **Stage 容器** 和多个 **轨道元素** 组成：

```html
<!-- Stage 容器：定义视频画布 -->
<div id="stage" 
     data-composition-id="my-video"  <!-- 必填：作品唯一标识 -->
     data-start="0"                   <!-- 开始时间（秒） -->
     data-width="1920"                 <!-- 视频宽度（像素） -->
     data-height="1080">               <!-- 视频高度（像素） -->
  
  <!-- 轨道元素：视频、图片、音频或文本 -->
  <video src="background.mp4" ...></video>
  <img src="logo.png" ... />
  <audio src="bgm.mp3" ...></audio>
  
</div>
```

### 核心属性说明

| 属性 | 适用元素 | 必填 | 说明 |
|------|----------|------|------|
| `data-composition-id` | stage | ✅ | 作品唯一标识符 |
| `data-start` | 所有元素 | ✅ | 开始时间（秒） |
| `data-duration` | 所有元素 | ✅ | 持续时长（秒） |
| `data-track-index` | 所有元素 | ✅ | 轨道层级（0=最底层） |
| `data-width` | stage | ✅ | 视频宽度（像素） |
| `data-height` | stage | ✅ | 视频高度（像素） |
| `data-volume` | audio | ❌ | 音量大小（0-1） |
| `data-loop` | video/audio | ❌ | 是否循环播放 |
| `data-fps` | stage | ❌ | 帧率（默认 30） |

### 轨道类型

#### 1. 视频轨道

```html
<video
  id="main-video"
  data-start="0"                    <!-- 开始时间 -->
  data-duration="10"               <!-- 持续 10 秒 -->
  data-track-index="0"              <!-- 第 0 层（最底层） -->
  src="./videos/intro.mp4"          <!-- 视频文件路径 -->
  muted                            <!-- 静音（可选） -->
  playsinline                      <!-- 内联播放（移动端必需）>
</video>
```

#### 2. 图片叠加轨道

```html
<img
  id="logo-overlay"
  data-start="2"                    <!-- 第 2 秒开始 -->
  data-duration="5"                <!-- 显示 5 秒 -->
  data-track-index="1"             <!-- 第 1 层（叠加在视频上） -->
  src="./images/brand-logo.png"
  style="
    position: absolute;            /* 绝对定位 */
    left: 100px;                   /* 左边距 */
    top: 50px;                     /* 顶边距 */
    width: 200px;                  /* 宽度 */
  "
/>
```

#### 3. 音频轨道

```html
<audio
  id="background-music"
  data-start="0"                   <!-- 从头开始 -->
  data-duration="30"               <!-- 持续 30 秒 -->
  data-track-index="99"            <!-- 第 99 层（最高层） -->
  data-volume="0.5"                <!-- 音量 50% -->
  src="./audio/bgm.mp3">
</audio>
```

#### 4. 文本轨道

```html
<div
  id="title-text"
  data-start="1"                   <!-- 第 1 秒出现 -->
  data-duration="4"                <!-- 显示 4 秒 -->
  data-track-index="2"             <!-- 第 2 层 -->
  style="
    position: absolute;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);  /* 居中显示 */
    font-size: 72px;              /* 字号 */
    font-weight: bold;            /* 粗体 */
    color: white;                /* 文字颜色 */
    text-shadow: 2px 2px 8px rgba(0,0,0,0.5);  /* 文字阴影 */
    font-family: Arial, sans-serif;
    text-align: center;
  ">
  精彩内容标题
</div>
```

---

## ✨ 动画效果

### GSAP 动画

#### 引入 GSAP 库

```html
<!-- CDN 引入（推荐） -->
<script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js"></script>
```

#### 常用动画示例

**淡入动画：**
```javascript
gsap.from('#element', {
  duration: 0.5,      // 动画持续时间（秒）
  opacity: 0,         // 从透明到不透明
  ease: 'power2.out'  // 缓动函数
});
```

**滑入动画：**
```javascript
gsap.from('#element', {
  duration: 1,
  x: -200,           // 从左侧滑入
  opacity: 0,
  ease: 'power3.out'
});
```

**缩放弹性动画：**
```javascript
gsap.from('#element', {
  duration: 0.8,
  scale: 0,           // 从无到有
  opacity: 0,
  ease: 'back.out(1.7)'  // 弹性效果
});
```

**时间线动画（依次入场）：**
```javascript
const tl = gsap.timeline();

tl.from('#logo', { duration: 0.5, y: -50, opacity: 0 })      // Logo 先入场
  .from('#title', { duration: 0.5, y: 50, opacity: 0 }, '-=0.3')  // 标题紧随其后
  .from('#subtitle', { duration: 0.5, opacity: 0 }, '-=0.2');      // 副标题最后
```

#### 常用缓动函数

| 函数 | 效果描述 |
|------|----------|
| `power1.out` | 慢入快出 |
| `power2.out` | 中等慢入快出 |
| `power3.out` | 明显慢入快出 |
| `back.out(1.7)` | 弹性回弹效果 |
| `elastic.out(1, 0.5)` | 弹簧效果 |
| `bounce.out` | 弹跳效果 |
| `power2.inOut` | 慢入慢出 |

### Lottie 动画

#### 引入 Lottie 库

```html
<script src="https://cdn.jsdelivr.net/npm/lottie-web@5.12.2/build/player/lottie.min.js"></script>
```

#### 使用 Lottie 动画

```html
<div id="lottie-container"
     data-start="0"
     data-duration="3"
     data-track-index="2"
     style="width: 200px; height: 200px; position: absolute; left: 50%; top: 50%;">
</div>

<script>
  const anim = lottie.loadAnimation({
    container: document.getElementById('lottie-container'),
    renderer: 'svg',
    loop: true,
    autoplay: true,
    path: './animations/loader.json'  // Lottie JSON 文件路径
  });
</script>
```

---

## 📁 完整示例项目

### 社交媒体短视频

创建 1080x1080 的 Instagram 风格短视频：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>社交媒体视频示例</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { 
      background: #000; 
      display: flex; 
      justify-content: center; 
      align-items: center;
      min-height: 100vh;
    }
  </style>
  <!-- GSAP 动画库 -->
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js"></script>
</head>
<body>

<!-- 视频舞台容器 -->
<div id="stage" 
     data-composition-id="social-media-post"
     data-start="0"
     data-width="1080"
     data-height="1080"
     data-fps="30">

  <!-- 第 0 层：背景视频 -->
  <video
    id="background-video"
    data-start="0"
    data-duration="10"
    data-track-index="0"
    src="./assets/background.mp4"
    muted
    playsinline>
  </video>

  <!-- 第 1 层：品牌 Logo -->
  <img
    id="brand-logo"
    data-start="0.5"
    data-duration="9.5"
    data-track-index="1"
    src="./assets/logo.png"
    style="position: absolute; left: 40px; top: 40px; width: 120px; opacity: 0;"
  />

  <!-- 第 2 层：主标题 -->
  <div
    id="main-title"
    data-start="1.5"
    data-duration="3"
    data-track-index="2"
    style="
      position: absolute;
      left: 50%;
      top: 45%;
      transform: translate(-50%, -50%);
      font-size: 64px;
      font-weight: 900;
      color: white;
      text-align: center;
      text-shadow: 0 4px 20px rgba(0,0,0,0.5);
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      opacity: 0;
    ">
    限时优惠
  </div>

  <!-- 第 3 层：副标题 -->
  <div
    id="sub-title"
    data-start="2.5"
    data-duration="3"
    data-track-index="3"
    style="
      position: absolute;
      left: 50%;
      top: 58%;
      transform: translate(-50%, -50%);
      font-size: 36px;
      color: #FFD700;
      text-align: center;
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      opacity: 0;
    ">
    全场 5 折起
  </div>

  <!-- 第 4 层：行动按钮 -->
  <div
    id="cta-button"
    data-start="4"
    data-duration="5"
    data-track-index="4"
    style="
      position: absolute;
      left: 50%;
      bottom: 120px;
      transform: translateX(-50%);
      padding: 20px 60px;
      background: linear-gradient(135deg, #FF6B6B, #FF8E53);
      border-radius: 50px;
      font-size: 32px;
      font-weight: bold;
      color: white;
      box-shadow: 0 10px 40px rgba(255,107,107,0.4);
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      opacity: 0;
    ">
    立即抢购 →
  </div>

  <!-- 第 99 层：背景音乐 -->
  <audio
    id="bgm"
    data-start="0"
    data-duration="10"
    data-track-index="99"
    data-volume="0.4"
    src="./assets/bgm.mp3">
  </audio>

</div>

<!-- 动画脚本 -->
<script>
  // 创建入场动画时间线
  const tl = gsap.timeline();

  // 1. Logo 从左上角滑入
  tl.to('#brand-logo', {
    duration: 0.6,
    opacity: 1,
    ease: 'power2.out'
  })

  // 2. 主标题缩放入场
  .to('#main-title', {
    duration: 0.8,
    opacity: 1,
    scale: 1,
    ease: 'back.out(1.7)'
  }, '-=0.3')

  // 3. 副标题淡入
  .to('#sub-title', {
    duration: 0.5,
    opacity: 1,
    ease: 'power2.out'
  }, '-=0.4')

  // 4. 按钮弹入
  .to('#cta-button', {
    duration: 0.6,
    opacity: 1,
    y: 0,
    ease: 'bounce.out'
  }, '-=0.2');

  // 标题入场动画（从下方滑入）
  gsap.from('#main-title', {
    duration: 0.8,
    y: 100,
    ease: 'power3.out'
  });
</script>

</body>
</html>
```

---

## 🛠️ 命令行工具

### 常用命令

| 命令 | 说明 |
|------|------|
| `npx hyperframes init <name>` | 初始化新项目 |
| `npx hyperframes preview` | 启动预览服务器 |
| `npx hyperframes render` | 渲染当前合成作品 |
| `npx hyperframes render --id <id>` | 渲染指定作品 |
| `npx hyperframes add <component>` | 添加组件 |
| `npx hyperframes --help` | 显示帮助信息 |

### 添加组件

```bash
# 白光闪烁过渡效果
npx hyperframes add flash-through-white

# Instagram 关注按钮
npx hyperframes add instagram-follow

# 数据图表动画
npx hyperframes add data-chart

# 倒计时组件
npx hyperframes add countdown

# 滚动文字
npx hyperframes add scroll-text
```

---

## 📊 输出质量设置

在 `hyperframes.config.js` 中配置渲染质量：

```javascript
export default {
  render: {
    fps: 30,           // 帧率：24, 30, 60
    quality: 'high',   // 质量：low, medium, high
    format: 'mp4',     // 格式：mp4, webm
    codec: 'h264'      // 编解码器：h264, h265
  }
};
```

### 质量级别

| 级别 | 分辨率示例 | 适用场景 |
|------|------------|----------|
| `low` | 720p | 预览、社交媒体快速分享 |
| `medium` | 1080p | 一般用途、微信公众号 |
| `high` | 4K (3840x2160) | 专业制作、广告投放 |

---

## ❓ 常见问题

### Q1: 渲染时提示 "FFmpeg not found"？

确保 FFmpeg 已正确安装并添加到系统 PATH：
```bash
ffmpeg -version
```

如果未安装，请参考上面的安装指南。

### Q2: 视频有黑边怎么办？

调整 CSS `object-fit` 属性确保视频填满画布：
```css
video {
  object-fit: cover;
  width: 100%;
  height: 100%;
}
```

或确保源视频比例与合成作品比例一致。

### Q3: 音频与视频不同步？

检查音频轨道时长设置：
- 确保音频 `data-duration` 不短于视频时长
- 或使用 `data-loop="true"` 让音频循环

### Q4: GSAP 动画不生效？

排查步骤：
1. ✅ 确认 GSAP 库已正确引入
2. ✅ 检查元素 ID 拼写正确
3. ✅ 确认脚本在 DOM 加载后执行
4. ✅ 检查浏览器控制台无报错

### Q5: 如何渲染指定作品？

如果项目中有多个合成作品，使用 `--id` 参数指定：
```bash
npx hyperframes render --id my-video-1
```

---

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建 Pull Request

---

## 📄 许可证

本项目基于 Apache License 2.0 开源。

HyperFrames 框架本身由 [HeyGen](https://heygen.com) 开发并开源。

---

## 🔗 相关链接

- [HyperFrames 官方文档](https://hyperframes.heygen.com)
- [HeyGen HyperFrames GitHub](https://github.com/heygen-com/hyperframes)
- [CodeBuddy 官网](https://codebuddy.ai)
- [GSAP 动画库](https://greensock.com/gsap/)
- [Lottie 动画库](https://lottiefiles.com/)

---

## 🙏 致谢

- [HeyGen](https://heygen.com) - HyperFrames 框架开发者
- [GSAP](https://greensock.com) - 优秀的动画库
- 所有贡献者和用户

---

*最后更新：2026年5月*
