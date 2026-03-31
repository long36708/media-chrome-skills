# Media Captions Button

## 组件概述

字幕按钮，切换字幕显示开关。当有字幕/副标题轨道可用时，优先选择字幕轨道。

## Slots

| Slot | 说明 |
|------|------|
| `on` | 字幕开启图标 |
| `off` | 字幕关闭图标 |
| `icon` | 单一元素（适合动画过渡） |

## 状态属性

| 属性 | 说明 |
|------|------|
| `mediasubtitleslist` | 字幕列表可用 |
| `mediasubtitlesshowing` | 当前有字幕显示 |

## 基础用法

```html
<media-controller defaultsubtitles>
  <video slot="media" src="video.mp4" playsinline muted crossorigin>
    <track label="English" kind="captions" srclang="en" src="captions.vtt">
  </video>
  <media-captions-button></media-captions-button>
</media-controller>
```

## 最佳实践

### 1. 无字幕时隐藏按钮

```css
media-captions-button:not([mediasubtitleslist]) {
  display: none;
}
```

### 2. 字幕开启时高亮

```css
media-captions-button[mediasubtitlesshowing] {
  --media-icon-color: #44aaff;
}
```

### 3. 自定义图标

```html
<media-captions-button>
  <span slot="on"><b><u>CC</u></b></span>
  <span slot="off">CC</span>
</media-captions-button>
```

### 4. 使用 icon slot 制作动画

```html
<media-captions-button>
  <span class="cc-icon" slot="icon">CC</span>
</media-captions-button>

<style>
  .cc-icon { transition: all 0.3s; }
  media-captions-button[aria-checked="true"] .cc-icon {
    font-weight: 700;
    text-decoration: underline;
    color: #ff4444;
  }
</style>
```

## 踩坑经验

### 坑1：字幕不显示

**问题**：点击字幕按钮后没有显示字幕。

**原因**：video 元素缺少 `crossorigin` 属性（跨域 VTT 文件），或 track 格式错误。

**解决方案**：
```html
<video slot="media" src="video.mp4" crossorigin>
  <track label="English" kind="captions" srclang="en" src="captions.vtt">
</video>
```

### 坑2：字幕按钮始终显示为关闭状态

**问题**：使用 `defaultsubtitles` 后字幕已开启，但按钮显示为 off。

**解决方案**：使用 `aria-checked` 属性而非 slot 来判断状态：
```css
media-captions-button[aria-checked="true"] .cc-icon {
  font-weight: 700;
}
```

### 坑3：VTT 文件跨域加载失败

**问题**：字幕文件从 CDN 加载但无法显示。

**解决方案**：确保 VTT 文件的 CORS 头配置正确，并在 video 元素上添加 `crossorigin` 属性。