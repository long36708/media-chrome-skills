# Media Volume Range

## 组件概述

音量滑块，显示当前音量级别并提供拖拽控制来调整音量。会自动根据音量可用性更新状态。

## 基础用法

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted></video>
  <media-control-bar>
    <media-mute-button></media-mute-button>
    <media-volume-range></media-volume-range>
  </media-control-bar>
</media-controller>
```

## 状态属性

| 属性 | 说明 |
|------|------|
| `mediavolume` | 当前音量值 (0-1) |
| `mediamuted` | 是否静音 |
| `mediavolumeunavailable` | 音量控制是否不可用（如 iOS） |

## 最佳实践

### 1. 音量不可用时自动隐藏

```css
media-volume-range[mediavolumeunavailable] {
  display: none;
}
```

### 2. 静音时改变颜色

```css
media-volume-range[mediamuted] {
  --media-range-track-active-color: #ff4444;
  --media-range-track-background: rgba(255, 68, 68, 0.3);
}
```

### 3. 悬停时展开

```html
<media-control-bar>
  <media-mute-button></media-mute-button>
  <media-volume-range class="expandable"></media-volume-range>
</media-control-bar>

<style>
  .expandable {
    width: 0;
    opacity: 0;
    overflow: hidden;
    transition: width 0.3s, opacity 0.3s;
  }

  media-control-bar:hover .expandable {
    width: 80px;
    opacity: 1;
  }
</style>
```

### 4. 垂直音量滑块

```css
media-volume-range.vertical {
  writing-mode: vertical-lr;
  direction: rtl;
  height: 100px;
  width: 30px;
}
```

## 踩坑经验

### 坑1：iOS 上音量滑块不可用

**问题**：在 iOS 设备上，拖动音量滑块无效。

**原因**：iOS 不允许 Web 页面控制设备音量。

**解决方案**：检测并隐藏音量控件：
```css
media-volume-range[mediavolumeunavailable] {
  display: none;
}
```

### 坑2：点击滑块但音量不变

**问题**：在 Firefox 上，点击音量滑块的位置和实际设置值不一致。

**原因**：Firefox 的 range input 样式处理与 Chrome 不同。

**解决方案**：确保使用 CSS 变量而非直接样式：
```css
media-volume-range {
  --media-range-track-height: 4px;
  --media-range-thumb-width: 12px;
  --media-range-thumb-height: 12px;
}
```

### 坑3：音量滑块和静音按钮状态不同步

**问题**：静音按钮和音量滑块显示的状态不一致。

**原因**：静音是独立于音量值的属性。

**解决方案**：确保两者在同一个 media-controller 内，状态会自动同步。