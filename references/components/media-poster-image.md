# Media Poster Image

## 组件概述

封面图片组件，在视频播放前显示预览图。播放开始后自动隐藏。支持占位图（如 blurhash）在真实图片加载前显示。

## 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `src` | string | 封面图片 URL |
| `placeholdersrc` | string | 占位图 URL（在 src 加载前显示） |

## Slots

| Slot | 说明 |
|------|------|
| `poster` | 必须使用此 slot 与 media-controller 关联 |

## 基础用法

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted></video>
  <media-poster-image slot="poster" src="poster.jpg"></media-poster-image>
</media-controller>
```

## 带占位图

```html
<media-poster-image
  slot="poster"
  src="https://example.com/poster.jpg"
  placeholdersrc="data:image/jpeg;base64,/9j/4AAQ..."
></media-poster-image>
```

## 最佳实践

### 1. 使用原生 img 替代（更好的性能）

如果不需要 JS 加载，可以直接使用 `<img>`：
```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted></video>
  <img slot="poster" src="poster.jpg" alt="视频封面"
       style="background-image: url('placeholder.jpg'); background-size: cover;">
</media-controller>
```

### 2. 封面淡出效果

```css
media-poster-image {
  opacity: 1;
  transition: opacity 0.5s;
}

media-controller[mediahasplayed] media-poster-image {
  opacity: 0;
  pointer-events: none;
}
```

### 3. 封面点击播放

使用 `slot="poster"` 后，点击封面会触发播放。如果不需要此行为，不要使用 poster slot。

### 4. 使用 video 的 poster 属性

```html
<!-- 简单方式：使用原生 poster -->
<video slot="media" src="video.mp4" poster="poster.jpg" playsinline muted></video>

<!-- Media Chrome 方式：使用 media-poster-image 组件 -->
<media-poster-image slot="poster" src="poster.jpg"></media-poster-image>
```

## 踩坑经验

### 坑1：封面不自动隐藏

**问题**：视频开始播放后封面仍然显示。

**原因**：`media-poster-image` 没有放在 `media-controller` 内部，或没有设置 `slot="poster"`。

**解决方案**：
```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  <!-- 必须在 controller 内部且有 slot="poster" -->
  <media-poster-image slot="poster" src="poster.jpg"></media-poster-image>
</media-controller>
```

### 坑2：封面加载导致布局偏移

**问题**：封面加载完成前，播放器区域大小跳动。

**解决方案**：使用 `placeholdersrc` 或预设 aspect-ratio：
```html
<media-controller style="aspect-ratio: 16/9; background: #000;">
  <video slot="media" src="video.mp4"></video>
  <media-poster-image slot="poster" src="poster.jpg"
    placeholdersrc="data:image/jpeg;base64,..."></media-poster-image>
</media-controller>
```

### 坑3：跨域封面图片无法加载

**问题**：从 CDN 加载的封面图片不显示。

**解决方案**：确保图片 URL 可公开访问，不需要认证。

### 坑4：封面与视频首帧闪烁

**问题**：封面消失后，视频第一帧还未渲染，出现黑色闪烁。

**解决方案**：在 video 标签上也设置 poster 属性作为兜底：
```html
<video slot="media" src="video.mp4" poster="poster.jpg" playsinline muted></video>
```