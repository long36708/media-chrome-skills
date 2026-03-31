# Media Fullscreen Button

## 组件概述

全屏按钮，切换全屏显示模式。图标会根据全屏状态自动变化。

## Slots

| Slot | 说明 |
|------|------|
| `enter` | 进入全屏图标 |
| `exit` | 退出全屏图标 |
| `icon` | 单一元素（适合动画过渡） |

## 状态属性

| 属性 | 说明 |
|------|------|
| `mediaisfullscreen` | 是否全屏 |
| `mediafullscreenunavailable` | 全屏是否不可用 |

## 基础用法

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted></video>
  <media-fullscreen-button></media-fullscreen-button>
</media-controller>
```

## 最佳实践

### 1. 全屏不可用时隐藏

```css
media-fullscreen-button[mediafullscreenunavailable] {
  display: none;
}
```

### 2. 全屏时高亮提示

```css
media-fullscreen-button[mediaisfullscreen] {
  --media-icon-color: #44ff44;
}
```

### 3. 自定义图标

```html
<media-fullscreen-button>
  <span slot="enter">⛶</span>
  <span slot="exit">⛶</span>
</media-fullscreen-button>
```

### 4. 自定义全屏目标

将整个区域全屏，而非仅播放器：
```html
<div id="player-wrapper">
  <media-controller fullscreenelement="player-wrapper">
    <video slot="media" src="video.mp4"></video>
  </media-controller>
  <div class="sidebar">侧边栏</div>
</div>

<style>
  #player-wrapper:fullscreen {
    background: #000;
  }
</style>
```

### 5. JavaScript 控制全屏

```javascript
const controller = document.querySelector('media-controller');

// 进入全屏
controller.requestFullscreen();

// 退出全屏
document.exitFullscreen();

// 监听全屏变化
controller.addEventListener('mediafullscreenchange', (e) => {
  console.log('全屏状态:', e.detail.fullscreen);
});
```

## 踩坑经验

### 坑1：iOS 不支持 Fullscreen API

**问题**：在 iOS Safari 上，全屏按钮不工作。

**原因**：iOS Safari 对 Fullscreen API 限制严格，仅支持 video 元素本身的 full screen。

**解决方案**：在 iOS 上隐藏全屏按钮，依赖系统原生全屏：
```css
@media (max-width: 768px) {
  media-fullscreen-button {
    display: none;
  }
}
```

### 坑2：全屏后控件样式丢失

**问题**：进入全屏后，控制栏样式不正确。

**解决方案**：为全屏状态单独设置样式：
```css
media-controller:fullscreen {
  background: #000;
}

media-controller:fullscreen media-control-bar {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
}
```

### 坑3：全屏后 `::backdrop` 背景色

**问题**：全屏时背景不是黑色。

**解决方案**：
```css
media-controller::backdrop {
  background: #000;
}
```

### 坑4：全屏按钮的 mediafullscreenunavailable 属性判断错误

**问题**：CSS 选择器 `media-fullscreen-button:not([mediafullscreenunavailable])` 导致按钮在支持全屏时被隐藏。

**解决方案**：正确的选择器应该是：
```css
/* 全屏不可用时隐藏 */
media-fullscreen-button[mediafullscreenunavailable] {
  display: none;
}
```