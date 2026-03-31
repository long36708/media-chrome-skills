# 防止布局偏移（CLS）

## 问题

视频播放器是导致 CLS（Cumulative Layout Shift）的常见原因，因为媒体文件的尺寸在加载前是未知的。这会导致页面内容在视频加载后跳动，影响用户体验和 Lighthouse 评分。

## 解决方案

### 方案一：设置 aspect-ratio（推荐）

在 `<media-controller>` 上设置 `aspect-ratio`，与视频内容比例匹配：

```html
<media-controller style="aspect-ratio: 16/9">
  <video
    slot="media"
    src="video.mp4"
    poster="poster.jpg"
    muted
    preload="none"
    crossorigin
  ></video>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-mute-button></media-mute-button>
    <media-volume-range></media-volume-range>
    <media-time-display></media-time-display>
    <media-time-range></media-time-range>
    <media-duration-display></media-duration-display>
    <media-playback-rate-button></media-playback-rate-button>
    <media-fullscreen-button></media-fullscreen-button>
  </media-control-bar>
</media-controller>
```

```css
media-controller:not([audio]) {
  display: block;
  max-width: 960px;
  aspect-ratio: 16 / 9;
  background: #000;
}
```

### 方案二：显式设置宽高

适用于不支持 `aspect-ratio` 的旧浏览器：

```html
<media-controller style="width: 800px; height: calc(800px * 9/16)">
  <video
    slot="media"
    src="video.mp4"
    poster="poster.jpg"
    muted
    preload="none"
    crossorigin
  ></video>
</media-controller>
```

### 方案三：poster 图占位

设置 `poster` 属性，浏览器会根据封面图尺寸预留空间：

```html
<video
  slot="media"
  src="video.mp4"
  poster="poster.jpg"
  preload="none"
></video>
```

## 最佳实践组合

```css
media-controller:not([audio]) {
  display: block;
  max-width: 960px;
  aspect-ratio: 16 / 9;
  background: #000;
}

video {
  width: 100%;
  height: fit-content; /* 修复 Safari 溢出问题 */
}
```

```html
<media-controller>
  <video
    slot="media"
    src="video.mp4"
    poster="https://image.mux.com/xxx/thumbnail.jpg"
    muted
    preload="none"
    crossorigin
  ></video>
  <!-- 控件 -->
</media-controller>
```

## 预加载策略

根据场景选择合适的 `preload` 值：

| 值 | 说明 | 适用场景 |
|------|------|----------|
| `none` | 不预加载 | 页面有多个视频，用户可能不播放 |
| `metadata` | 只加载元数据（尺寸、时长等） | 默认推荐 |
| `auto` | 预加载全部 | 首屏唯一的视频 |

## 隐藏未定义元素

Web Components 加载需要时间，未加载完成的组件会显示为空 HTML 元素，导致布局跳动：

```css
/* 隐藏未定义的 Web Components */
:not(:defined) {
  display: none;
}

/* 加载完成后显示 */
media-controller:defined {
  display: block;
}
```

## 音频播放器

音频播放器不需要固定宽高比，但应设置合理的默认尺寸避免跳动：

```css
media-controller[audio] {
  display: block;
  max-width: 600px;
}
```
