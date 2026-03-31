# Media Time Range

## 组件概述

时间轴进度条，指示当前播放位置并提供拖拽控制来跳转到新位置。悬停时会显示预览时间码和缩略图（如果配置了 VTT 缩略图文件）。

## 基础用法

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted crossorigin></video>
  <media-control-bar>
    <media-time-range></media-time-range>
  </media-control-bar>
</media-controller>
```

## Slots

| Slot | 说明 |
|------|------|
| `preview` | 预览元素容器（thumbnail, time-display, chapter-display） |
| `current` | 当前时间指示器（跟随进度移动） |
| `thumb` | 自定义拖拽滑块图标 |

## 状态属性

| 属性 | 说明 |
|------|------|
| `mediatime` | 当前播放时间 |
| `mediaduration` | 总时长 |
| `mediabuffered` | 缓冲进度 |
| `mediapaused` | 是否暂停 |
| `medialoading` | 是否正在加载 |

## CSS 变量

| 变量 | 说明 |
|------|------|
| `--media-range-track-height` | 轨道高度 |
| `--media-range-track-background` | 轨道背景色 |
| `--media-range-track-border-radius` | 轨道圆角 |
| `--media-range-thumb-opacity` | 滑块透明度 |
| `--media-range-bar-height` | 进度条高度 |
| `--media-time-range-buffered-color` | 缓冲颜色 |
| `--media-time-range-progress-color` | 进度颜色 |
| `--media-preview-thumbnail-max-width` | 缩略图最大宽度 |
| `--media-preview-thumbnail-max-height` | 缩略图最大高度 |
| `--media-preview-thumbnail-object-fit` | 缩略图填充方式 |
| `--media-preview-time-margin` | 预览时间偏移 |

## 最佳实践

### 1. 启用缩略图预览

添加 metadata track：
```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline crossorigin>
    <track default label="thumbnails" kind="metadata" src="thumbnails.vtt">
  </video>
  <media-control-bar>
    <media-time-range></media-time-range>
  </media-control-bar>
</media-controller>
```

### 2. 启用章节标记

```html
<video slot="media" src="video.mp4">
  <track default kind="chapters" src="chapters.vtt">
  <track default kind="metadata" label="thumbnails" src="thumbnails.vtt">
</video>
```

### 3. 自定义当前时间指示器

```html
<media-time-range>
  <media-time-display slot="current"></media-time-display>
  <div part="arrow" slot="current"></div>
</media-time-range>
```

### 4. 自定义滑块样式

```css
media-time-range {
  --media-range-track-height: 6px;
  --media-range-track-border-radius: 3px;
  --media-range-thumb-width: 14px;
  --media-range-thumb-height: 14px;
  --media-time-range-progress-color: #ff4444;
  --media-time-range-buffered-color: rgba(255, 255, 255, 0.3);
}
```

### 5. 暂停/加载时改变颜色

```css
media-time-range[mediapaused] {
  --media-time-range-progress-color: #888;
}

media-time-range[medialoading] {
  --media-time-range-progress-color: #ffaa00;
}
```

### 6. 移除默认预览元素

```html
<media-time-range>
  <span slot="preview"></span>
</media-time-range>
```

### 7. 自定义缩略图尺寸

```css
media-time-range {
  --media-preview-thumbnail-max-width: 200px;
  --media-preview-thumbnail-max-height: 112px;
}
```

### 8. 竖屏视频缩略图

```css
media-time-range {
  --media-preview-thumbnail-max-width: 120px;
  --media-preview-thumbnail-max-height: 213px;
  --media-preview-thumbnail-object-fit: fill;
}
```

## 踩坑经验

### 坑1：缩略图不显示

**问题**：已配置 thumbnails track，但悬停时不显示缩略图。

**原因**：
1. 缺少 `crossorigin` 属性（跨域图片）
2. track 没有 `default` 属性
3. VTT 文件格式错误

**解决方案**：
```html
<!-- 必须添加 crossorigin -->
<video slot="media" src="video.mp4" crossorigin>
  <!-- 必须有 default 属性 -->
  <track default label="thumbnails" kind="metadata" src="thumbnails.vtt">
</video>
```

### 坑2：缩略图模糊或变形

**问题**：缩略图显示不正确，模糊或拉伸。

**解决方案**：
```css
media-time-range {
  /* 使用 contain 保持比例，而非 fill */
  --media-preview-thumbnail-object-fit: contain;
  --media-preview-thumbnail-max-width: 180px;
  --media-preview-thumbnail-max-height: 101px;
}
```

### 坑3：拖拽进度条后视频不跳转

**问题**：在移动端拖动进度条后，视频没有跳转到对应位置。

**原因**：触摸事件被阻止或 range input 事件处理延迟。

**解决方案**：确保没有 CSS 阻止触摸事件：
```css
media-time-range {
  touch-action: none;
}
```

### 坑4：进度条在 Firefox 上样式异常

**问题**：Firefox 上的进度条背景颜色不正确。

**解决方案**：使用 Media Chrome 提供的 CSS 变量而非直接样式：
```css
/* 不要这样做 */
media-time-range input[type=range] { background: red; }

/* 应该这样做 */
media-time-range {
  --media-time-range-progress-color: red;
}
```

### 坑5：实时流的 time-range 行为

**问题**：在直播流中，time-range 的行为不符合预期。

**解决方案**：直播流需要设置 `defaultstreamtype="live"`：
```html
<media-controller defaultstreamtype="live">
  <video slot="media" src="live.m3u8"></video>
  <media-live-button></media-live-button>
</media-controller>
```