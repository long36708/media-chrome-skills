# Media Seek Backward Button

## 组件概述

快退按钮，点击回退指定秒数。

## 属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `seekoffset` | number | 30 | 快退秒数 |

## Slots

| Slot | 说明 |
|------|------|
| `icon` | 自定义图标 |

## 基础用法

```html
<!-- 默认快退 30 秒 -->
<media-seek-backward-button></media-seek-backward-button>

<!-- 自定义快退 10 秒 -->
<media-seek-backward-button seekoffset="10"></media-seek-backward-button>
```

## 最佳实践

### 1. 自定义图标

```html
<media-seek-backward-button>
  <span slot="icon">Back 10s</span>
</media-seek-backward-button>
```

### 2. 与 controller 的键盘快退偏移保持一致

```html
<media-controller keyboardbackwardseekoffset="15">
  <video slot="media" src="video.mp4" playsinline muted></video>
  <media-control-bar>
    <media-seek-backward-button seekoffset="15"></media-seek-backward-button>
  </media-control-bar>
</media-controller>
```

## 踩坑经验

### 坑1：快退到负数时间

**问题**：点击快退后时间变为负数。

**原因**：Media Chrome 会自动将时间限制为 0，不会出现负数。

### 坑2：快退后视频暂停

**问题**：某些浏览器上快退后视频自动暂停。

**原因**：这是浏览器原生行为，与 Media Chrome 无关。

**解决方案**：如果需要保持播放状态，可以监听 seek 事件后恢复播放。