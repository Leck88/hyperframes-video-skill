# HyperFrames 完整指南

> 本文档提供 HyperFrames 框架的完整技术参考。

## 项目信息

- **官网**: https://hyperframes.heygen.com
- **GitHub**: https://github.com/heygen-com/hyperframes
- **版本**: Apache 2.0 开源许可

## 系统要求

| 组件 | 最低版本 | 说明 |
|------|----------|------|
| Node.js | >= 22 | 用于运行 CLI 工具 |
| FFmpeg | 最新稳定版 | 用于视频编码和解码 |

### FFmpeg 安装指南

**Windows:**
```powershell
# 使用 winget (推荐)
winget install ffmpeg

# 或手动下载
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

## 核心包架构

| 包名 | 说明 |
|------|------|
| `hyperframes` | CLI 命令行工具 |
| `@hyperframes/core` | 解析器、生成器、Linter |
| `@hyperframes/engine` | Puppeteer + FFmpeg 捕获引擎 |
| `@hyperframes/producer` | 完整渲染流水线 |
| `@hyperframes/studio` | 浏览器可视化编辑器 |
| `@hyperframes/player` | Web Components 播放器 |

## HTML 属性详解

### Stage 容器属性

```html
<div id="stage" 
     data-composition-id="unique-id"
     data-start="0"
     data-width="1920"
     data-height="1080"
     data-fps="30"
     data-background-color="#000000">
```

| 属性 | 默认值 | 说明 |
|------|--------|------|
| `data-composition-id` | - | 必填，合成作品唯一ID |
| `data-start` | 0 | 开始时间（秒） |
| `data-width` | 1920 | 视频宽度（像素） |
| `data-height` | 1080 | 视频高度（像素） |
| `data-fps` | 30 | 帧率 |
| `data-background-color` | #000000 | 背景色 |

### 轨道元素属性

所有轨道元素（video、img、audio、div）都支持以下属性：

```html
<element data-start="0" 
         data-duration="5" 
         data-track-index="1"
         data-loop="false"
         data-volume="1">
```

| 属性 | 类型 | 说明 |
|------|------|------|
| `data-start` | number | 开始时间（秒） |
| `data-duration` | number | 持续时长（秒） |
| `data-track-index` | number | 轨道索引（0=最底层） |
| `data-loop` | boolean | 是否循环播放 |
| `data-volume` | number | 音量 0-1（仅音频） |

## 常用轨道类型

### 1. 视频轨道

```html
<video
  id="main-video"
  data-start="0"
  data-duration="10"
  data-track-index="0"
  src="./videos/intro.mp4"
  muted
  playsinline
  loop="false">
</video>
```

### 2. 图片轨道

```html
<img
  id="overlay-image"
  data-start="2"
  data-duration="5"
  data-track-index="1"
  src="./images/logo.png"
  style="
    position: absolute;
    left: 100px;
    top: 50px;
    width: 200px;
  " />
```

### 3. 音频轨道

```html
<audio
  id="background-music"
  data-start="0"
  data-duration="30"
  data-track-index="99"
  data-volume="0.5"
  src="./audio/bgm.mp3">
</audio>
```

### 4. 文本轨道

```html
<div
  id="title-text"
  data-start="1"
  data-duration="3"
  data-track-index="2"
  style="
    position: absolute;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);
    font-size: 72px;
    font-weight: bold;
    color: white;
    text-shadow: 2px 2px 8px rgba(0,0,0,0.5);
    font-family: Arial, sans-serif;
  ">
  Hello World
</div>
```

## GSAP 动画集成

### 引入 GSAP

```html
<!-- CDN 引入 -->
<script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js"></script>

<!-- 或使用模块化引入 -->
<script type="module">
  import gsap from 'https://cdn.jsdelivr.net/npm/gsap@3.12.5/+esm';
</script>
```

### 常用动画模式

#### 入场动画

```javascript
// 从左侧滑入
gsap.from('#element', {
  duration: 1,
  x: -200,
  opacity: 0,
  ease: 'power3.out'
});

// 缩放入场
gsap.from('#element', {
  duration: 0.8,
  scale: 0,
  opacity: 0,
  ease: 'back.out(1.7)'
});

// 淡入
gsap.from('#element', {
  duration: 0.5,
  opacity: 0,
  ease: 'power2.out'
});
```

#### 时间线动画

```javascript
const tl = gsap.timeline();

// 依次入场
tl.from('#logo', { duration: 0.5, y: -50, opacity: 0 })
  .from('#title', { duration: 0.5, y: 50, opacity: 0 }, '-=0.3')
  .from('#subtitle', { duration: 0.5, opacity: 0 }, '-=0.2');
```

#### 带延迟的动画

```javascript
gsap.to('#element', {
  duration: 1,
  rotation: 360,
  delay: 2,  // 等待 2 秒后开始
  ease: 'power2.inOut'
});
```

### 常见缓动函数

| 函数 | 效果 |
|------|------|
| `power1.out` | 慢入快出 |
| `power2.out` | 更明显的慢入快出 |
| `power3.out` | 最明显的慢入快出 |
| `back.out(1.7)` | 弹性效果 |
| `elastic.out(1, 0.5)` | 弹簧效果 |
| `bounce.out` | 弹跳效果 |
| `power2.inOut` | 慢入慢出 |

## Lottie 动画集成

### 引入 Lottie

```html
<script src="https://cdn.jsdelivr.net/npm/lottie-web@5.12.2/build/player/lottie.min.js"></script>
```

### 使用 Lottie 动画

```html
<lottie-player
  id="lottie-animation"
  data-start="0"
  data-duration="3"
  data-track-index="2"
  src="./animations/loader.json"
  style="width: 200px; height: 200px; position: absolute; left: 50%; top: 50%;">
</lottie-player>

<script>
  const anim = lottie.loadAnimation({
    container: document.getElementById('lottie-animation'),
    renderer: 'svg',
    loop: true,
    autoplay: true,
    path: './animations/loader.json'
  });
</script>
```

## 组件扩展

### 官方组件

| 组件名 | 功能 |
|--------|------|
| `flash-through-white` | 白光闪烁过渡 |
| `instagram-follow` | Instagram 关注按钮 |
| `data-chart` | 数据图表动画 |
| `countdown` | 倒计时组件 |
| `scroll-text` | 滚动文字 |

### 添加组件

```bash
npx hyperframes add <component-name>
```

### 自定义组件

在 `src/components/` 目录创建自定义组件：

```html
<!-- src/components/highlight-box.html -->
<div class="highlight-box" data-start="0" data-duration="5" data-track-index="1">
  <style>
    .highlight-box {
      position: absolute;
      left: 50%;
      top: 50%;
      transform: translate(-50%, -50%);
      padding: 40px 60px;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      border-radius: 20px;
      box-shadow: 0 20px 60px rgba(102, 126, 234, 0.4);
    }
  </style>
  <slot></slot>
</div>
```

## 配置文件

### hyperframes.config.js

```javascript
export default {
  // 合成作品目录
  compositions: './src/compositions',
  
  // 输出目录
  output: './dist',
  
  // 资产目录
  assets: './src/assets',
  
  // 渲染设置
  render: {
    fps: 30,
    quality: 'high',  // low, medium, high
    format: 'mp4',
    codec: 'h264'
  },
  
  // 预览设置
  preview: {
    port: 3000,
    open: true
  }
};
```

## 常见问题

### Q: 渲染时 FFmpeg 报错？

确保已安装 FFmpeg 并添加到系统 PATH：
```bash
ffmpeg -version
```

### Q: 视频有黑边？

调整 CSS `object-fit` 或确保源视频比例与合成作品比例一致：
```css
video {
  object-fit: cover;
  width: 100%;
  height: 100%;
}
```

### Q: 音频不同步？

确保音频 `data-duration` 与视频时长匹配，或使用 `data-loop` 让音频循环。

### Q: GSAP 动画不工作？

检查：
1. GSAP 是否正确引入
2. 元素 ID 是否正确
3. 脚本是否在 DOM 加载后执行

## 快捷键

| 命令 | 说明 |
|------|------|
| `npx hyperframes init` | 创建新项目 |
| `npx hyperframes preview` | 启动预览服务器 |
| `npx hyperframes render` | 渲染当前合成作品 |
| `npx hyperframes render --id <id>` | 渲染指定作品 |
| `npx hyperframes add <component>` | 添加组件 |
| `npx hyperframes --help` | 显示帮助 |

## 输出质量设置

| 质量 | 分辨率示例 | 适用场景 |
|------|------------|----------|
| `low` | 720p | 预览、社交媒体 |
| `medium` | 1080p | 一般用途 |
| `high` | 4K | 专业制作 |

## 最佳实践

1. **资源优化**: 视频文件建议使用 H.264 编码，图片使用 WebP 格式
2. **时长控制**: 社交媒体视频建议 15-60 秒
3. **轨道管理**: 复杂场景使用更多轨道分层
4. **预览优先**: 渲染前先预览确认效果
5. **版本控制**: 将 HTML 文件加入 Git 便于追踪修改
