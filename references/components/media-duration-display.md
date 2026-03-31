# Media Duration Display

## 组件概述

总时长显示组件，仅显示媒体的总时长。这是一个纯显示组件，自动从关联的 media-controller 获取时长。

## 基础用法

```html
<media-duration-display></media-duration-display>
```

## 状态属性

| 属性 | 说明 |
|------|------|
| `mediaduration` | 总时长 |

## 最佳实践

### 1. 与 time-display 配合使用

```html
<media-control-bar>
  <media-play-button></media-play-button>
  <media-time-display></media-time-display>
  <media-time-range></media-time-range>
  <media-duration-display></media-duration-display>
</media-control-bar>
```

### 2. 更推荐使用 showduration

直接使用 `media-time-display showduration` 一个组件即可：
```html
<!-- 推荐 -->
<media-time-display showduration></media-time-display>

<!-- 也可以，但多一个组件 -->
<media-time-display></media-time-display>
<span>/</span>
<media-duration-display></media-duration-display>
```

## 踩坑经验

### 坑1：时长显示为 NaN

**问题**：媒体加载前显示 `NaN:NaN`。

**解决方案**：使用 `defaultduration` 提供预设值：
```html
<media-controller defaultduration="134">
  <video slot="media" src="video.mp4" preload="none"></video>
  <media-duration-display></media-duration-display>
</media-controller>
```