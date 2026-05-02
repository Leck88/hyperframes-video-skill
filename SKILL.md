---
name: hyperframes-video
description: |
  使用 HyperFrames 框架创建 AI 驱动的 HTML 视频合成作品。当用户需要创建视频、动画、演示文稿，
  或使用 "Write HTML, Render video" 理念制作视频内容时，应使用此技能。支持视频轨道、图片叠加、
  音频同步、GSAP 动画、Lottie 动画、产品宣传视频、社交媒体短视频等。触发场景包括：
  创建视频、制作动画、渲染 MP4、HTML 视频合成、使用 HeyGen HyperFrames。
---

# HyperFrames 视频创作技能

> 📖 **完整使用说明请参考**: [README.md](references/README.md)  
> 🎨 **示例模板**: [templates/](references/templates/)

## 概述

HyperFrames 是由 HeyGen 开源的视频渲染框架，核心理念：**"Write HTML, Render video"**

## 快速开始

### 初始化项目
```bash
npx hyperframes init my-video
cd my-video
```

### 预览和渲染
```bash
npx hyperframes preview    # 浏览器预览
npx hyperframes render     # 渲染 MP4
```

## 基础语法

```html
<!-- Stage 容器 -->
<div id="stage"
     data-composition-id="my-video"
     data-width="1920"
     data-height="1080">

  <!-- 视频轨道 -->
  <video data-start="0" data-duration="10"
         data-track-index="0" src="bg.mp4" muted playsinline></video>

  <!-- 图片叠加 -->
  <img data-start="1" data-duration="5"
       data-track-index="1" src="logo.png"
       style="position: absolute; left: 50px; top: 50px; width: 200px;" />

  <!-- 文本轨道 -->
  <div data-start="2" data-duration="3" data-track-index="2"
       style="position: absolute; font-size: 48px; color: white;">
    产品标题
  </div>

  <!-- 音频轨道 -->
  <audio data-start="0" data-duration="10"
         data-track-index="99" data-volume="0.5" src="bgm.mp3"></audio>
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
| `data-volume` | ❌ | 音量（0-1） |

## GSAP 动画

### 引入库
```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js"></script>
```

### 常用动画

**滑入动画:**
```javascript
gsap.from('#element', { duration: 1, x: -200, opacity: 0, ease: 'power3.out' });
```

**缩放弹性动画:**
```javascript
gsap.from('#element', { duration: 0.8, scale: 0, opacity: 0, ease: 'back.out(1.7)' });
```

**时间线动画:**
```javascript
const tl = gsap.timeline();
tl.to('#logo', { duration: 1, opacity: 1, scale: 1 })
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

## 示例模板

### 产品宣传视频 (RTX 4080 SUPER)

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>产品宣传视频</title>
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js"></script>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { background: #000; display: flex; justify-content: center; align-items: center; min-height: 100vh; font-family: 'Segoe UI', Arial, sans-serif; }
    .spec-box { padding: 8px 20px; background: rgba(0,255,65,0.15); border: 2px solid #00FF41; border-radius: 8px; }
    .price-tag { padding: 15px 40px; background: linear-gradient(135deg, #FFD700, #FFA500); color: #000; font-weight: bold; border-radius: 10px; }
  </style>
</head>
<body>

<div id="stage" data-composition-id="product-promo" data-width="1920" data-height="1080">

  <!-- 背景视频 -->
  <video data-start="0" data-duration="15" data-track-index="0"
         src="./assets/bg-video.mp4" muted playsinline loop></video>

  <!-- 顶部绿色边框 -->
  <div data-start="0" data-duration="15" data-track-index="1"
       style="position: absolute; top: 0; left: 0; right: 0; height: 80px; background: linear-gradient(180deg, #00FF41 0%, transparent 100%);"></div>

  <!-- 底部边框 -->
  <div data-start="0" data-duration="15" data-track-index="1"
       style="position: absolute; bottom: 0; left: 0; right: 0; height: 150px; background: linear-gradient(0deg, #00FF41 0%, transparent 100%);"></div>

  <!-- GPU 产品图 -->
  <img id="gpu-product" data-start="0.5" data-duration="14"
       data-track-index="2" src="./assets/gpu-image.png"
       style="position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); width: 900px; opacity: 0;" />

  <!-- Logo -->
  <img id="logo" data-start="0.3" data-duration="14"
       data-track-index="3" src="./assets/logo.png"
       style="position: absolute; left: 60px; top: 20px; width: 180px; opacity: 0;" />

  <!-- 产品名称 -->
  <div id="product-name" data-start="2" data-duration="3" data-track-index="4"
       style="position: absolute; left: 60px; top: 200px; font-size: 72px; font-weight: 900; color: white; opacity: 0;">
    RTX 4080 SUPER
  </div>

  <!-- 规格参数 -->
  <div id="specs" data-start="3" data-duration="10" data-track-index="4"
       style="position: absolute; left: 60px; top: 320px; display: flex; flex-direction: column; gap: 15px;">
    <div class="spec-box" style="opacity: 0; transform: translateX(-50px);">
      <span style="color: #00FF41; font-weight: bold;">CUDA 核心</span>
      <span style="color: white; margin-left: 20px;">10,240</span>
    </div>
    <div class="spec-box" style="opacity: 0; transform: translateX(-50px);">
      <span style="color: #00FF41; font-weight: bold;">显存</span>
      <span style="color: white; margin-left: 20px;">16GB GDDR6X</span>
    </div>
    <div class="spec-box" style="opacity: 0; transform: translateX(-50px);">
      <span style="color: #00FF41; font-weight: bold;">功耗</span>
      <span style="color: white; margin-left: 20px;">320W</span>
    </div>
  </div>

  <!-- 价格标签 -->
  <div id="price" data-start="6" data-duration="5" data-track-index="5"
       style="position: absolute; right: 100px; bottom: 200px; opacity: 0;">
    <div class="price-tag" style="font-size: 48px;">¥ 8,999</div>
    <div style="color: #00FF41; text-align: center; margin-top: 10px; font-size: 24px;">⭐⭐⭐⭐⭐ 4.9 分</div>
  </div>

  <!-- 背景音乐 -->
  <audio data-start="0" data-duration="15" data-track-index="99"
         data-volume="0.3" src="./assets/bgm.mp3"></audio>
</div>

<script>
  // 产品宣传动画时间线
  const tl = gsap.timeline();

  // 1. GPU 产品图淡入
  tl.to('#gpu-product', { duration: 1, opacity: 1, ease: 'power2.out' })

  // 2. Logo 出现
  .to('#logo', { duration: 0.5, opacity: 1, ease: 'power2.out' }, '-=0.8')

  // 3. 产品名称
  .to('#product-name', { duration: 0.8, opacity: 1, x: 0, ease: 'back.out(1.7)' }, '-=0.5')

  // 4. 规格参数依次出现
  .to('#specs .spec-box', {
    duration: 0.5,
    opacity: 1,
    x: 0,
    stagger: 0.2,
    ease: 'power2.out'
  }, '-=0.3')

  // 5. 价格标签弹入
  .to('#price', { duration: 0.6, opacity: 1, scale: 1, ease: 'back.out(1.7)' }, '-=0.2');
</script>

</body>
</html>
```

### 社交媒体短视频 (9:16 竖屏)

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>社交媒体视频</title>
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js"></script>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { background: #000; display: flex; justify-content: center; align-items: center; min-height: 100vh; }
    .gradient-btn { background: linear-gradient(135deg, #FF6B6B, #FF8E53); padding: 20px 50px; border-radius: 50px; color: white; font-size: 28px; font-weight: bold; box-shadow: 0 10px 40px rgba(255,107,107,0.4); }
  </style>
</head>
<body>

<div id="stage" data-composition-id="social-post" data-width="1080" data-height="1920">

  <!-- 渐变背景 -->
  <div data-start="0" data-duration="15" data-track-index="0"
       style="position: absolute; inset: 0; background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);"></div>

  <!-- 装饰光效 -->
  <div data-start="0" data-duration="15" data-track-index="1"
       style="position: absolute; top: -50%; left: -50%; width: 200%; height: 200%; background: radial-gradient(circle at 30% 30%, rgba(255,107,107,0.3) 0%, transparent 50%);"></div>

  <!-- Logo -->
  <img id="logo" data-start="0.5" data-duration="14" data-track-index="2"
       src="./assets/logo.png"
       style="position: absolute; left: 40px; top: 80px; width: 150px; opacity: 0;" />

  <!-- 主标题 -->
  <div id="main-title" data-start="1.5" data-duration="4" data-track-index="3"
       style="position: absolute; left: 50%; top: 40%; transform: translate(-50%, -50%);
              font-size: 80px; font-weight: 900; color: white; text-align: center; opacity: 0;">
    限时特惠
  </div>

  <!-- 副标题 -->
  <div id="sub-title" data-start="2.5" data-duration="4" data-track-index="3"
       style="position: absolute; left: 50%; top: 52%; transform: translate(-50%, -50%);
              font-size: 40px; color: #FFD700; text-align: center; opacity: 0;">
    全场低至 5 折
  </div>

  <!-- 产品图片 -->
  <img id="product-img" data-start="3" data-duration="10" data-track-index="2"
       src="./assets/product.png"
       style="position: absolute; left: 50%; top: 70%; transform: translate(-50%, -50%);
              width: 600px; border-radius: 20px; opacity: 0;" />

  <!-- CTA 按钮 -->
  <div id="cta" data-start="5" data-duration="8" data-track-index="4"
       style="position: absolute; left: 50%; bottom: 150px; transform: translateX(-50%); opacity: 0;">
    <div class="gradient-btn">立即抢购 →</div>
  </div>

  <!-- 背景音乐 -->
  <audio data-start="0" data-duration="15" data-track-index="99" data-volume="0.4" src="./assets/bgm.mp3"></audio>
</div>

<script>
  const tl = gsap.timeline();

  tl.to('#logo', { duration: 0.5, opacity: 1, ease: 'power2.out' })
    .to('#main-title', { duration: 0.8, opacity: 1, scale: 1, ease: 'back.out(1.7)' }, '-=0.2')
    .to('#sub-title', { duration: 0.5, opacity: 1, ease: 'power2.out' }, '-=0.3')
    .to('#product-img', { duration: 0.8, opacity: 1, y: 0, ease: 'power2.out' }, '-=0.3')
    .to('#cta', { duration: 0.6, opacity: 1, y: 0, ease: 'bounce.out' });
</script>

</body>
</html>
```

## 常用动画效果

### 打字机效果
```javascript
function typeWriter(element, text, speed = 100) {
  let i = 0;
  element.textContent = '';
  function type() {
    if (i < text.length) {
      element.textContent += text.charAt(i);
      i++;
      setTimeout(type, speed);
    }
  }
  type();
}
```

### 数字滚动效果
```javascript
function animateNumber(element, start, end, duration) {
  const range = end - start;
  const startTime = performance.now();
  function update(currentTime) {
    const elapsed = currentTime - startTime;
    const progress = Math.min(elapsed / duration, 1);
    const value = Math.floor(progress * range + start);
    element.textContent = value.toLocaleString();
    if (progress < 1) requestAnimationFrame(update);
  }
  requestAnimationFrame(update);
}
```

### 脉冲闪烁效果
```javascript
gsap.to('#element', {
  duration: 0.3,
  scale: 1.1,
  repeat: 3,
  yoyo: true,
  ease: 'power2.inOut'
});
```

## 命令速查

| 命令 | 说明 |
|------|------|
| `npx hyperframes init <name>` | 初始化项目 |
| `npx hyperframes preview` | 预览 |
| `npx hyperframes render` | 渲染 |
| `npx hyperframes add <component>` | 添加组件 |

## 参考资源

- 官方文档: https://hyperframes.heygen.com
- GSAP 文档: https://greensock.com/gsap/
- GitHub: https://github.com/Leck88/hyperframes-video-skill
