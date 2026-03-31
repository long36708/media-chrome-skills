# Media Preview Thumbnail

## 组件概述

预览缩略图组件，悬停时间轴时自动显示。由 `<media-time-range>` 内部自动渲染，通常不需要直接使用。

> 此组件由 `<media-time-range>` 自动管理。下面的文档适用于高级自定义场景。

## 使用方式

通过在 video 元素中添加 thumbnails metadata track 自动启用：
```html
<video slot="media" src="video.mp4" crossorigin>
  <track default label="thumbnails" kind="metadata" src="thumbnails.vtt">
</video>
```

## CSS 变量

通过 `media-time-range` 设置缩略图尺寸：

| 变量 | 说明 |
|------|------|
| `--media-preview-thumbnail-max-width` | 缩略图最大宽度 |
| `--media-preview-thumbnail-max-height` | 缩略图最大高度 |
| `--media-preview-thumbnail-object-fit` | 填充方式：`contain`（默认）/ `fill` |

## 最佳实践

### 1. 自定义缩略图尺寸

```css
media-time-range {
  --media-preview-thumbnail-max-width: 200px;
  --media-preview-thumbnail-max-height: 112px;
}
```

### 2. 竖屏视频缩略图

```css
media-time-range {
  --media-preview-thumbnail-max-width: 120px;
  --media-preview-thumbnail-max-height: 213px;
  --media-preview-thumbnail-object-fit: fill;
}
```

### 3. 保持宽高比（默认行为）

默认使用 `object-fit: contain`，保持缩略图原始比例：
```css
media-time-range {
  --media-preview-thumbnail-max-width: 200px;
  --media-preview-thumbnail-max-height: 200px;
  /* contain 是默认值，不设也会保持比例 */
}
```

## 踩坑经验

### 坑1：缩略图不显示

**原因**：缺少 `crossorigin` 属性、track 没有 `default` 属性、或 VTT 格式错误。

**解决方案**：
```html
<video slot="media" src="video.mp4" crossorigin>
  <track default label="thumbnails" kind="metadata" src="thumbnails.vtt">
</video>
```

### 坑2：使用 fill 导致缩略图变形

**解决方案**：使用 `contain` 或确保缩略图比例与设定尺寸一致。

### 坑3：缩略图位置偏移

**问题**：缩略图显示位置不正确。

**解决方案**：调整预览时间偏移：
```css
media-time-range {
  --media-preview-time-margin: 0 0 -10px;
}
```