# Slots 和控件定位

Media Chrome 使用 Slot 系统来定位控件，理解 Slots 是构建自定义播放器布局的关键。

---

## Slot 概述

Slots 是 Web Components 的特性，允许将元素放置在组件的特定位置。

---

## media-controller Slots

### media（必需）

媒体元素插槽，放置 `<video>`、`<audio>` 或其他兼容媒体元素。

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
</media-controller>
```

### poster

封面图片插槽，播放前显示。

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  <media-poster-image slot="poster" src="poster.jpg"></media-poster-image>
</media-controller>
```

### 默认 Slot（bottom-chrome）

底部控件区域，最常用。

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  <!-- 没有 slot 属性 = 默认 slot = 底部 -->
  <media-control-bar>
    <media-play-button></media-play-button>
  </media-control-bar>
</media-controller>
```

### top-chrome

顶部控件区域。

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  
  <div slot="top-chrome">
    <media-text-display>视频标题</media-text-display>
  </div>
  
  <media-control-bar>
    <media-play-button></media-play-button>
  </media-control-bar>
</media-controller>
```

### centered-chrome

居中控件区域，位于视频上方。

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  
  <media-play-button slot="centered-chrome"></media-play-button>
</media-controller>
```

### middle-chrome

中间区域，位于 top-chrome 和 bottom-chrome 之间。

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  
  <div slot="middle-chrome">
    自定义内容，如字幕渲染区域
  </div>
</media-controller>
```

---

## Slot 位置示意图

```
┌─────────────────────────────────────────────────┐
│               slot="top-chrome"                 │
├─────────────────────────────────────────────────┤
│                                                 │
│                                                 │
│                                                 │
│                                                 │
│            slot="centered-chrome"               │
│               (居中叠加层)                       │
│                                                 │
│                                                 │
│                                                 │
│                                                 │
│               slot="middle-chrome"              │
├─────────────────────────────────────────────────┤
│            默认 Slot (bottom-chrome)            │
└─────────────────────────────────────────────────┘
```

---

## 常见布局模式

### 标准播放器

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-mute-button></media-mute-button>
    <media-time-range></media-time-range>
    <media-fullscreen-button></media-fullscreen-button>
  </media-control-bar>
</media-controller>
```

### 带标题的播放器

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  
  <!-- 顶部标题 -->
  <div slot="top-chrome" class="title-bar">
    <h3>视频标题</h3>
  </div>
  
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-time-range></media-time-range>
  </media-control-bar>
</media-controller>

<style>
.title-bar {
  padding: 10px;
  background: linear-gradient(transparent, rgba(0,0,0,0.7));
}
</style>
```

### 大播放按钮（居中）

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  
  <!-- 居中大播放按钮 -->
  <media-play-button slot="centered-chrome"></media-play-button>
  
  <media-control-bar>
    <media-mute-button></media-mute-button>
    <media-time-range></media-time-range>
  </media-control-bar>
</media-controller>
```

### 移动端风格

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline></video>
  
  <!-- 居中按钮组 -->
  <div slot="centered-chrome" class="center-buttons">
    <media-seek-backward-button></media-seek-backward-button>
    <media-play-button></media-play-button>
    <media-seek-forward-button></media-seek-forward-button>
  </div>
</media-controller>

<style>
.center-buttons {
  display: flex;
  gap: 20px;
  align-items: center;
}
</style>
```

### 音频播放器

音频播放器只有一个默认 slot：

```html
<media-controller audio>
  <audio slot="media" src="audio.mp3"></audio>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-time-range></media-time-range>
    <media-time-display showduration></media-time-display>
  </media-control-bar>
</media-controller>
```

---

## 响应式 Slot 使用

### 移动端居中 + 桌面端底部

```html
<style>
  .desktop { display: none; }
  .mobile { display: block; }
  
  @media (min-width: 768px) {
    .desktop { display: block; }
    .mobile { display: none; }
  }
</style>

<media-controller>
  <video slot="media" src="video.mp4"></video>
  
  <!-- 移动端：居中按钮 -->
  <div slot="centered-chrome" class="mobile">
    <media-play-button></media-play-button>
  </div>
  
  <!-- 桌面端：底部控件条 -->
  <media-control-bar class="desktop">
    <media-play-button></media-play-button>
    <media-time-range></media-time-range>
  </media-control-bar>
</media-controller>
```

---

## 嵌套控件条

可以在不同 slot 中放置多个 `<media-control-bar>`：

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  
  <!-- 顶部控件 -->
  <media-control-bar slot="top-chrome">
    <media-captions-button></media-captions-button>
    <media-settings-menu-button></media-settings-menu-button>
  </media-control-bar>
  
  <!-- 底部控件 -->
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-mute-button></media-mute-button>
    <media-time-range></media-time-range>
    <media-fullscreen-button></media-fullscreen-button>
  </media-control-bar>
</media-controller>
```

---

## 自定义 Slot 内容

Slot 中可以放置任意 HTML：

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  
  <!-- 自定义内容 -->
  <div slot="top-chrome">
    <span class="badge">LIVE</span>
    <span class="viewers">1,234 观看</span>
  </div>
  
  <div slot="centered-chrome">
    <media-loading-indicator></media-loading-indicator>
    <media-play-button></media-play-button>
  </div>
  
  <media-control-bar>
    <!-- 控件 -->
  </media-control-bar>
</media-controller>
```

---

## 控件条自动布局

`<media-control-bar>` 提供自动布局：

1. **自动缩放**：空间不足时缩小控件
2. **自动扩展**：`<media-time-range>` 自动填充剩余空间
3. **自动换行**：支持多行控件条

```html
<!-- 时间轴自动扩展 -->
<media-control-bar>
  <media-play-button></media-play-button>
  <!-- 固定宽度控件 -->
  <media-mute-button></media-mute-button>
  <!-- 自动扩展 -->
  <media-time-range></media-time-range>
  <!-- 固定宽度控件 -->
  <media-fullscreen-button></media-fullscreen-button>
</media-control-bar>
```

---

## 外部控件定位

控件可以放在 `<media-controller>` 外部：

```html
<media-controller id="player">
  <video slot="media" src="video.mp4"></video>
</media-controller>

<!-- 外部控件条 -->
<media-control-bar mediacontroller="player" style="width: 100%;">
  <media-play-button></media-play-button>
  <media-time-range></media-time-range>
</media-control-bar>
```

---

## 层叠顺序

从低到高：

1. 媒体元素（视频/音频）
2. `poster` slot
3. `middle-chrome` slot
4. `top-chrome` 和默认 slot（bottom-chrome）
5. `centered-chrome` slot（最高层）

---

## 最佳实践

1. **移动端优先**：使用 `centered-chrome` 提供大触摸目标
2. **渐进增强**：底部控件条作为基础，居中按钮作为增强
3. **响应式**：使用 CSS 控制不同 slot 的显示/隐藏
4. **简洁**：避免在一个 slot 中放置过多控件
