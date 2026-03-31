# Media Seek Forward Button

## 组件概述

快进按钮，点击跳转指定秒数。

## 属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `seekoffset` | number | 30 | 快进秒数 |

## Slots

| Slot | 说明 |
|------|------|
| `icon` | 自定义图标 |

## 基础用法

```html
<!-- 默认快进 30 秒 -->
<media-seek-forward-button></media-seek-forward-button>

<!-- 自定义快进 10 秒 -->
<media-seek-forward-button seekoffset="10"></media-seek-forward-button>
```

## 最佳实践

### 1. 自定义图标

```html
<media-seek-forward-button>
  <span slot="icon">Forward 10s</span>
</media-seek-forward-button>
```

### 2. 与 controller 的键盘快进偏移保持一致

```html
<media-controller keyboardforwardseekoffset="15">
  <video slot="media" src="video.mp4" playsinline muted></video>
  <media-control-bar>
    <media-seek-forward-button seekoffset="15"></media-seek-forward-button>
  </media-control-bar>
</media-controller>
```

## 踩坑经验

### 坑1：快进超出视频总时长

**问题**：点击快进后，时间超过了视频总时长。

**原因**：Media Chrome 会自动将时间限制在有效范围内，不会超出。

### 坑2：在直播流中快进无效

**问题**：在直播流中使用 seek-forward-button 无效。

**原因**：直播流通常不支持随机跳转。

**解决方案**：直播场景中使用 `media-live-button` 替代。