# 响应式设计

Media Chrome 提供了多种响应式设计方案，帮助构建适应不同屏幕尺寸的播放器。

---

## 断点系统

### 默认断点

| 名称 | 宽度 | 属性 |
|------|------|------|
| sm | 384px | `breakpointsm` |
| md | 576px | `breakpointmd` |
| lg | 768px | `breakpointlg` |
| xl | 960px | `breakpointxl` |

### 自定义断点

```html
<media-controller breakpoints="sm:300 md:500 lg:800 xl:1000">
  <video slot="media" src="video.mp4"></video>
</media-controller>
```

> 注意：设置自定义断点会覆盖所有默认断点。

### 断点使用

```css
/* 移动优先：默认隐藏桌面控件 */
media-controller .desktop-only {
  display: none;
}

/* 中等屏幕显示桌面控件 */
media-controller[breakpointmd] .desktop-only {
  display: block;
}

/* 中等屏幕隐藏移动端控件 */
media-controller[breakpointmd] .mobile-only {
  display: none;
}
```

### 监听断点变化

```javascript
const controller = document.querySelector('media-controller');

controller.addEventListener('breakpointchange', (e) => {
  // e.detail: ['sm', 'md', 'lg']
  console.log('Active breakpoints:', e.detail);
});
```

---

## 容器查询（Container Queries）

容器查询基于播放器尺寸（而非页面尺寸）进行响应式设计。

### 浏览器支持

容器查询是较新的 CSS 特性，请检查 [浏览器支持](https://caniuse.com/css-container-queries)。

### 配置容器

```css
media-controller {
  container: media-chrome / inline-size;
}
```

### 使用容器查询

```css
/* 默认：隐藏中心控件 */
.center {
  display: none;
}

/* 小屏幕：显示中心控件，隐藏底部控件条 */
@container (max-width: 420px) {
  .center {
    display: flex;
  }
  media-control-bar {
    display: none;
  }
}

/* 中等屏幕：显示中心控件和底部控件条 */
@container (min-width: 420px) and (max-width: 590px) {
  .center {
    display: flex;
  }
  media-control-bar {
    display: flex;
  }
  /* 隐藏重复控件 */
  media-control-bar media-play-button,
  media-control-bar media-seek-backward-button,
  media-control-bar media-seek-forward-button {
    display: none;
  }
}

/* 大屏幕：隐藏中心控件，显示完整控件条 */
@container (min-width: 590px) {
  .center {
    display: none;
  }
  media-control-bar {
    display: flex;
  }
}
```

---

## 响应式布局示例

### 移动端 + 桌面端切换

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted></video>
  
  <!-- 移动端：居中按钮 -->
  <div slot="centered-chrome" class="mobile-only">
    <media-seek-backward-button></media-seek-backward-button>
    <media-play-button></media-play-button>
    <media-seek-forward-button></media-seek-forward-button>
  </div>
  
  <!-- 桌面端：底部控件条 -->
  <media-control-bar>
    <media-play-button class="desktop-only"></media-play-button>
    <media-seek-backward-button class="desktop-only"></media-seek-backward-button>
    <media-seek-forward-button class="desktop-only"></media-seek-forward-button>
    <media-mute-button></media-mute-button>
    <media-volume-range></media-volume-range>
    <media-time-range></media-time-range>
    <media-fullscreen-button></media-fullscreen-button>
  </media-control-bar>
</media-controller>

<style>
media-controller {
  --media-primary-color: #fff;
  --media-secondary-color: rgba(0, 0, 0, 0.7);
}

/* 移动优先 */
.desktop-only {
  --media-control-display: none;
}

/* 桌面端 */
media-controller[breakpointmd] .desktop-only {
  --media-control-display: unset;
}

media-controller[breakpointmd] .mobile-only {
  --media-control-display: none;
}
</style>
```

### 渐进式控件显示

```css
/* 基础控件：始终显示 */
media-play-button,
media-mute-button,
media-time-range,
media-fullscreen-button {
  /* 始终显示 */
}

/* 次要控件：中等屏幕以上 */
@media (min-width: 576px) {
  media-time-display,
  media-duration-display {
    display: block;
  }
}

/* 高级控件：大屏幕 */
@media (min-width: 768px) {
  media-volume-range,
  media-pip-button,
  media-settings-menu-button {
    display: block;
  }
}
```

---

## CSS 变量响应式

### 使用 CSS 变量控制显示

```css
media-controller {
  /* 默认隐藏 */
  --media-control-display: none;
}

media-controller[breakpointmd] {
  /* 中等屏幕显示 */
  --media-control-display: flex;
}
```

### 控件尺寸响应式

```css
/* 大屏幕放大控件 */
media-controller[breakpointxl] {
  --media-control-height: 56px;
  --media-control-padding: 16px;
  --media-font-size: 16px;
}
```

---

## 时间轴响应式

### 小屏幕简化

```css
/* 小屏幕：隐藏预览缩略图 */
@media (max-width: 480px) {
  media-time-range media-preview-thumbnail {
    display: none;
  }
}

/* 小屏幕：缩小滑块 */
media-controller:not([breakpointmd]) media-time-range {
  --media-range-thumb-width: 12px;
  --media-range-thumb-height: 12px;
  --media-range-track-height: 3px;
}
```

---

## 控件条响应式

### 自动缩放

`<media-control-bar>` 会自动处理：
- 空间不足时缩小控件
- `<media-time-range>` 自动扩展填充剩余空间

```html
<media-control-bar>
  <media-play-button></media-play-button>
  <media-mute-button></media-mute-button>
  <!-- time-range 会自动扩展 -->
  <media-time-range></media-time-range>
  <media-fullscreen-button></media-fullscreen-button>
</media-control-bar>
```

### 手动控制

```css
/* 小屏幕隐藏音量滑块 */
@media (max-width: 640px) {
  media-volume-range {
    display: none;
  }
}
```

---

## 防止布局偏移（CLS）

### 设置固定宽高比

```css
media-controller:not([audio]) {
  display: block;
  max-width: 960px;
  aspect-ratio: 16 / 9;
  background: #000;
}

/* Safari 修复 */
video {
  width: 100%;
  height: fit-content;
}
```

### 预设容器

```html
<div style="max-width: 960px; aspect-ratio: 16/9; background: #000;">
  <media-controller>
    <video slot="media" src="video.mp4"></video>
  </media-controller>
</div>
```

---

## 移动端特殊处理

### iOS 内联播放

```html
<video slot="media" src="video.mp4" playsinline></video>
```

### 触摸优化

```css
media-controller {
  touch-action: manipulation;
}

/* 增大触摸区域 */
media-control-bar button {
  min-width: 44px;
  min-height: 44px;
}
```

### 隐藏移动端不可用功能

```css
/* 移动端通常没有音量控制 */
@media (max-width: 768px) {
  media-volume-range[mediavolumeunavailable] {
    display: none;
  }
}

/* 移动端隐藏画中画 */
@media (max-width: 768px) {
  media-pip-button {
    display: none;
  }
}
```

---

## 完整响应式示例

```html
<media-controller breakpoints="sm:320 md:480 lg:768 xl:1024">
  <video
    slot="media"
    src="video.mp4"
    playsinline
    muted
    crossorigin>
    <track kind="metadata" label="thumbnails" src="thumbnails.vtt">
  </video>
  
  <!-- 居中控件（移动端） -->
  <div slot="centered-chrome" class="center-controls">
    <media-seek-backward-button></media-seek-backward-button>
    <media-play-button></media-play-button>
    <media-seek-forward-button></media-seek-forward-button>
  </div>
  
  <!-- 底部控件条 -->
  <media-control-bar>
    <media-play-button class="hide-mobile"></media-play-button>
    <media-mute-button></media-mute-button>
    <media-volume-range class="hide-medium"></media-volume-range>
    <media-time-display class="hide-small"></media-time-display>
    <media-time-range></media-time-range>
    <media-duration-display class="hide-small"></media-duration-display>
    <media-pip-button class="hide-medium"></media-pip-button>
    <media-fullscreen-button></media-fullscreen-button>
  </media-control-bar>
</media-controller>

<style>
media-controller {
  display: block;
  aspect-ratio: 16 / 9;
  background: #000;
  --media-primary-color: #fff;
  --media-secondary-color: rgba(0, 0, 0, 0.7);
}

/* 居中控件默认隐藏 */
.center-controls {
  display: none;
}

/* 小屏幕：显示居中控件，隐藏底部重复控件 */
@media (max-width: 480px) {
  .center-controls {
    display: flex;
  }
  .hide-mobile {
    display: none !important;
  }
}

/* 中等屏幕隐藏 */
.hide-medium {
  display: block;
}

@media (max-width: 768px) {
  .hide-medium {
    display: none !important;
  }
}

/* 小屏幕隐藏 */
.hide-small {
  display: block;
}

@media (max-width: 480px) {
  .hide-small {
    display: none !important;
  }
}
</style>
```
