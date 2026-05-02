---
name: hyperframes-video
description: |
  使用 HyperFrames 框架创建 AI 驱动的 HTML 视频合成作品。当用户需要创建视频、动画、演示文稿，
  或使用 "Write HTML, Render video" 理念制作视频内容时，应使用此技能。支持视频轨道、图片叠加、
  音频同步、GSAP 动画、Lottie 动画等。触发场景包括：创建视频、制作动画、渲染 MP4、
  HTML 视频合成、使用 HeyGen HyperFrames。
---

# HyperFrames 视频创作技能

## 概述

HyperFrames 是由 HeyGen 开源的视频渲染框架，其核心理念是 **"Write HTML, Render video"**。通过将 HTML 作为视频描述语言，任何 HTML/CSS/JS 编写的场景都可以在本地渲染成真正的视频文件。

## 核心特性

| 特性 | 说明 |
|------|------|
| HTML 原生 | 合成作品使用标准 HTML + data-* 属性定义 |
| AI 优先 | 专为 AI Agent 设计，AI 已原生理解 HTML |
| 确定性渲染 | 相同输入 = 相同输出，适合自动化流水线 |
| 多轨道支持 | 视频、图片、音频轨道分层叠加 |
| 动画支持 | GSAP、Lottie、CSS、Three.js 帧适配器 |

## 工作流程

### 1. 初始化项目

```bash
npx hyperframes init <project-name>
cd <project-name>
```

### 2. 预览视频

```bash
npx hyperframes preview
```

浏览器中实时预览，支持热重载。

### 3. 渲染视频

```bash
npx hyperframes render
```

输出 MP4 文件到 `dist/` 目录。

## HTML 合成作品语法

### 基础结构

```html
<div id="stage" 
     data-composition-id="my-video" 
     data-start="0" 
     data-width="1920" 
     data-height="1080">
  
  <!-- 视频轨道 -->
  <video
    id="clip-1"
    data-start="0"
    data-duration="5"
    data-track-index="0"
    src="intro.mp4"
    muted
    playsinline
  ></video>
  
  <!-- 图片叠加 -->
  <img
    id="overlay"
    data-start="2"
    data-duration="3"
    data-track-index="1"
    src="logo.png"
    style="width: 200px; left: 50px; top: 50px;"
  />
  
  <!-- 音频轨道 -->
  <audio
    id="bg-music"
    data-start="0"
    data-duration="9"
    data-track-index="2"
    data-volume="0.5"
    src="music.wav"
  ></audio>
  
</div>
```

### 核心数据属性

| 属性 | 必填 | 说明 |
|------|------|------|
| `data-composition-id` | 是 | 合成作品唯一标识 |
| `data-start` | 是 | 元素开始时间（秒） |
| `data-duration` | 是 | 元素持续时长（秒） |
| `data-track-index` | 是 | 轨道索引（0=最底层） |
| `data-width` | 是 | 合成作品宽度（像素） |
| `data-height` | 是 | 合成作品高度（像素） |
| `data-volume` | 否 | 音频音量（0-1） |

### 常用轨道类型

1. **视频轨道** (`<video>`): 使用 `src` 指定视频文件
2. **图片轨道** (`<img>`): 使用 `src` 指定图片文件
3. **音频轨道** (`<audio>`): 使用 `src` 指定音频文件
4. **文本轨道** (`<div>`/`<span>`): 内联 HTML 内容

### CSS 定位与动画

使用标准 CSS 定位叠加层：

```html
<img id="logo" src="logo.png" 
     data-start="2" data-duration="5" data-track-index="1"
     style="position: absolute; left: 100px; top: 80px; width: 300px; opacity: 0;" />
```

结合 GSAP 实现入场动画：

```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js"></script>
<script>
  gsap.from('#logo', { 
    duration: 0.5, 
    opacity: 0, 
    scale: 0.8, 
    ease: 'power2.out' 
  });
</script>
```

## 添加组件

使用 CLI 添加即用型组件：

```bash
npx hyperframes add flash-through-white   # 白光闪烁过渡
npx hyperframes add instagram-follow      # 社交媒体关注叠加
npx hyperframes add data-chart            # 数据图表动画
```

## 系统要求

- Node.js >= 22
- FFmpeg (用于视频编码)

### 安装 FFmpeg

**macOS:**
```bash
brew install ffmpeg
```

**Windows:**
```bash
winget install ffmpeg
# 或从 https://ffmpeg.org/download.html 下载
```

**Linux:**
```bash
sudo apt install ffmpeg
```

## 常用命令速查

| 命令 | 说明 |
|------|------|
| `npx hyperframes init <name>` | 初始化新项目 |
| `npx hyperframes preview` | 浏览器预览 |
| `npx hyperframes render` | 渲染 MP4 |
| `npx hyperframes add <component>` | 添加组件 |
| `npx hyperframes --help` | 查看帮助 |

## 输出目录结构

```
my-video/
├── src/
│   ├── compositions/      # HTML 合成作品
│   ├── assets/             # 资源文件
│   └── styles/             # CSS 文件
├── dist/                   # 渲染输出
│   └── my-video.mp4
├── package.json
└── hyperframes.config.js
```

## 示例场景

### 1. 社交媒体视频

创建带有 Logo、文字标题、背景音乐的短视频：

```html
<div id="stage" data-composition-id="social-post" data-start="0" 
     data-width="1080" data-height="1080">
  
  <video id="bg" data-start="0" data-duration="10" 
         data-track-index="0" src="background.mp4" muted playsinline></video>
  
  <img id="logo" data-start="0.5" data-duration="9.5" 
       data-track-index="1" src="brand-logo.png"
       style="position: absolute; left: 40px; top: 40px; width: 120px;" />
  
  <div id="title" data-start="1" data-duration="3" 
       data-track-index="2"
       style="position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); 
              font-size: 48px; color: white; text-align: center;">
    精彩内容
  </div>
  
  <audio id="music" data-start="0" data-duration="10" 
         data-track-index="3" data-volume="0.3" src="bgm.mp3"></audio>
</div>
```

### 2. 产品展示动画

结合 GSAP 创建入场动画：

```html
<div id="stage" data-composition-id="product-showcase" 
     data-width="1920" data-height="1080">
  
  <img id="product" data-start="0" data-duration="5" 
       data-track-index="0" src="product.png"
       style="position: absolute; left: 960px; top: 540px; 
              transform: translate(-50%, -50%); width: 600px; opacity: 0;" />
  
  <div id="text" data-start="1.5" data-duration="3" data-track-index="1"
       style="position: absolute; bottom: 150px; font-size: 36px; color: #333;">
    新品上市
  </div>
  
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js"></script>
  <script>
    const tl = gsap.timeline();
    tl.to('#product', { duration: 1, opacity: 1, scale: 1, ease: 'back.out(1.7)' })
      .from('#text', { duration: 0.5, y: 50, opacity: 0 });
  </script>
</div>
```

## 最佳实践

1. **确定分辨率**: 在 `<div id="stage">` 中明确设置 `data-width` 和 `data-height`
2. **轨道分层**: 使用 `data-track-index` 控制叠加顺序，数值越小越底层
3. **资源路径**: 使用相对路径 `src="./assets/video.mp4"` 便于项目迁移
4. **时长匹配**: 确保所有轨道总时长不超过最长的那个轨道
5. **预览调试**: 先用 `preview` 确保效果正确再渲染

## 参考资源

详细文档见 `references/hyperframes-guide.md`。
