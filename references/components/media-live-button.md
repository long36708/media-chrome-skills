# Media Live Button

## 组件概述

直播指示器按钮，显示直播状态（红色圆点），点击可跳转到直播点。

## Slots

| Slot | 说明 |
|------|------|
| `indicator` | 自定义直播指示器（默认红色圆点） |
| `text` | 自定义文本（默认 "LIVE"） |
| `spacer` | 指示器和文本之间的间隔 |

## 状态属性

| 属性 | 说明 |
|------|------|
| `medialivestate` | 直播状态 |
| `mediatimeislive` | 当前时间是否在直播边缘 |

## CSS 变量

| 变量 | 说明 |
|------|------|
| `--media-live-button-indicator-color` | 指示器颜色（默认红色） |

## 基础用法

```html
<media-controller defaultstreamtype="live">
  <hls-video slot="media" src="live.m3u8"></hls-video>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-live-button></media-live-button>
  </media-control-bar>
</media-controller>
```

## 最佳实践

### 1. 自定义指示器和文本

```html
<media-live-button>
  <svg slot="indicator" width="16" height="16" viewBox="0 0 16 16">
    <circle cx="8" cy="8" r="8" fill="red"></circle>
  </svg>
  <span slot="text">直播中</span>
</media-live-button>
```

### 2. 在直播时改变颜色

```css
media-live-button[mediatimeislive] {
  --media-live-button-indicator-color: green;
}
```

### 3. 配合 liveedgeoffset 使用

```html
<media-controller 
  defaultstreamtype="live" 
  liveedgeoffset="5"
  seektoliveoffset="3">
  <hls-video slot="media" src="live.m3u8"></hls-video>
  <media-live-button></media-live-button>
</media-controller>
```

## 踩坑经验

### 坑1：直播按钮不显示

**原因**：未设置 `defaultstreamtype="live"`。

**解决方案**：
```html
<media-controller defaultstreamtype="live">
  <hls-video slot="media" src="live.m3u8"></hls-video>
</media-controller>
```

### 坑2：点击直播按钮后指示器闪烁

**原因**：`liveedgeoffset` 和 `seektoliveoffset` 值相同，导致跳转后刚好在边缘反复触发。

**解决方案**：`seektoliveoffset` 设为比 `liveedgeoffset` 略小的值：
```html
<media-controller liveedgeoffset="10" seektoliveoffset="7">
```