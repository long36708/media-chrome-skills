# Media Play Button

## 组件概述

播放/暂停按钮，用于切换媒体播放状态。这是 Media Chrome 中最核心的控制组件之一。

## 基础功能

- 当媒体播放时，显示 `pause` slot 内容
- 当媒体暂停时，显示 `play` slot 内容
- 自动响应媒体状态变化

## Slots 使用

### play / pause slot
```html
<media-play-button>
  <span slot="play">▶</span>
  <span slot="pause">⏸</span>
</media-play-button>
```

### icon slot（单一元素）
使用 `icon` slot 可以用一个元素表示两种状态，适合制作动画效果：

```html
<media-play-button>
  <span class="play-icon" slot="icon">
    <span class="play-state">▶</span>
    <span class="pause-state">⏸</span>
  </span>
</media-play-button>

<style>
  .play-state { display: block; }
  .pause-state { display: none; }
  
  media-play-button:not([mediapaused]) .play-state { display: none; }
  media-play-button:not([mediapaused]) .pause-state { display: block; }
</style>
```

## 最佳实践

### 1. 大播放按钮居中显示
```html
<media-controller>
  <video slot="media" src="video.mp4" muted playsinline></video>
  
  <!-- 居中大播放按钮 -->
  <media-play-button slot="centered-chrome" class="big-play-button">
    <svg slot="icon" viewBox="0 0 24 24">
      <circle cx="12" cy="12" r="12" fill="rgba(0,0,0,0.6)"/>
      <path d="M10 8l6 4-6 4V8z" fill="white"/>
    </svg>
  </media-play-button>
</media-controller>

<style>
  .big-play-button {
    --media-icon-size: 64px;
    opacity: 1;
    transition: opacity 0.3s;
  }
  
  media-controller[mediahasplayed] .big-play-button {
    opacity: 0;
    pointer-events: none;
  }
</style>
```

### 2. 响应式按钮尺寸
```css
/* 移动端较小 */
@media (max-width: 768px) {
  media-play-button {
    --media-icon-size: 32px;
  }
}

/* 桌面端较大 */
@media (min-width: 769px) {
  media-play-button {
    --media-icon-size: 40px;
  }
}
```

### 3. 自定义悬停效果
```css
media-play-button {
  transition: all 0.2s ease;
  --media-icon-color: #ffffff;
  --media-control-background: rgba(0, 0, 0, 0.6);
}

media-play-button:hover {
  --media-control-background: rgba(255, 255, 255, 0.2);
  transform: scale(1.1);
}

media-play-button:active {
  transform: scale(0.95);
}
```

## 踩坑经验

### 坑1：没有 muted 属性导致自动播放失败
**问题**：在现代浏览器中，没有 `muted` 属性的媒体元素会阻止自动播放，导致播放按钮点击无响应。

**解决方案**：
```html
<!-- 错误 -->
<video slot="media" src="video.mp4"></video>

<!-- 正确 -->
<video slot="media" src="video.mp4" muted playsinline></video>
```

### 坑2：iOS 设备上点击后自动全屏
**问题**：在 iOS Safari 上，点击播放按钮后视频会自动进入全屏，破坏页面布局。

**解决方案**：
```html
<video 
  slot="media" 
  src="video.mp4" 
  playsinline 
  webkit-playsinline
></video>
```

### 坑3：按钮状态更新延迟
**问题**：网络延迟导致点击播放按钮后，图标状态更新不及时，用户体验差。

**解决方案**：添加 loading 状态指示
```html
<media-play-button>
  <span slot="icon">
    <span class="icon-play">▶</span>
    <span class="icon-pause">⏸</span>
    <span class="icon-loading">⟳</span>
  </span>
</media-play-button>

<style>
  .icon-loading { display: none; }
  
  media-play-button[medialoading] .icon-play,
  media-play-button[medialoading] .icon-pause {
    display: none;
  }
  media-play-button[medialoading] .icon-loading {
    display: block;
    animation: spin 1s linear infinite;
  }
  
  @keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
  }
</style>
```

### 坑4：外层容器影响点击区域
**问题**：将播放按钮放在 `media-control-bar` 中时，可能被其他组件遮挡或点击区域不够大。

**解决方案**：
```css
media-play-button {
  min-width: 44px; /* 触摸友好 */
  min-height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
}
```

### 坑5：与键盘快捷键冲突
**问题**：用户使用空格键播放时，可能会触发页面滚动或其他默认行为。

**解决方案**：
```html
<media-controller nohotkeys>
  <!-- 禁用所有键盘快捷键 -->
</media-controller>

<!-- 或者只禁用特定快捷键 -->
<media-controller hotkeys="nospace">
  <!-- 禁用空格键快捷键 -->
</media-controller>
```

## 高级技巧

### 1. 双击快进
```html
<media-play-button id="playButton" class="double-click-button"></media-play-button>

<script>
const playButton = document.getElementById('playButton');
let lastClick = 0;

playButton.addEventListener('click', (e) => {
  const now = Date.now();
  if (now - lastClick < 300) {
    // 双击事件：快进
    const controller = playButton.closest('media-controller');
    const video = controller.querySelector('video');
    video.currentTime += 10;
  }
  lastClick = now;
});
</script>
```

### 2. 长按加速播放
```html
<media-play-button id="playButton"></media-play-button>

<script>
const playButton = document.getElementById('playButton');
let longPressTimer;

playButton.addEventListener('mousedown', () => {
  longPressTimer = setTimeout(() => {
    // 长按事件：加速播放
    const controller = playButton.closest('media-controller');
    const video = controller.querySelector('video');
    video.playbackRate = 2;
  }, 800);
});

playButton.addEventListener('mouseup', () => {
  clearTimeout(longPressTimer);
  const video = playButton.closest('media-controller').querySelector('video');
  video.playbackRate = 1;
});
</script>
```

### 3. 自定义播放进度环
```html
<media-play-button>
  <svg class="progress-ring" slot="icon" viewBox="0 0 100 100">
    <circle class="ring-bg" cx="50" cy="50" r="45" fill="none" stroke="rgba(255,255,255,0.2)" stroke-width="6"/>
    <circle class="ring-progress" cx="50" cy="50" r="45" fill="none" stroke="white" stroke-width="6" 
            stroke-dasharray="283" stroke-dashoffset="283"/>
    <path d="M40 30l20 20-20 20" stroke="white" stroke-width="4" fill="none"/>
  </svg>
</media-play-button>

<style>
  .progress-ring circle {
    transform: rotate(-90deg);
    transform-origin: 50% 50%;
  }
  
  /* JavaScript 需要更新 stroke-dashoffset */
</style>
```

## 状态属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `mediapaused` | boolean | 媒体是否暂停 |
| `medialoading` | boolean | 媒体是否正在加载 |
| `mediahasplayed` | boolean | 媒体是否已经开始播放过 |

## CSS 变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `--media-icon-size` | 24px | 图标大小 |
| `--media-icon-color` | #ffffff | 图标颜色 |
| `--media-control-background` | transparent | 按钮背景 |
| `--media-control-hover-background` | rgba(255,255,255,0.2) | 悬停背景 |

## 事件监听

```javascript
const playButton = document.querySelector('media-play-button');

// 监听播放状态变化
playButton.addEventListener('click', () => {
  console.log('播放按钮被点击');
});

// 监听媒体状态变化
const controller = document.querySelector('media-controller');
controller.addEventListener('mediaplaychange', (e) => {
  console.log('播放状态改变:', e.detail.paused);
});
```