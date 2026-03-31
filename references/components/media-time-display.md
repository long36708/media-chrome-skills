# Media Time Display

## 组件概述

时间显示组件，显示当前播放时间、剩余时间或总时长。支持点击切换显示模式。

## 属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `showduration` | boolean | false | 同时显示总时长（格式：当前/总时长） |
| `remaining` | boolean | false | 默认显示剩余时间 |
| `toggle` | boolean | false | 点击切换显示模式（当前/剩余） |
| `showhours` | boolean | false | 总是显示小时 |

## 状态属性

| 属性 | 说明 |
|------|------|
| `mediatime` | 当前播放时间 |
| `mediaduration` | 总时长 |

## 基础用法

```html
<!-- 只显示当前时间 -->
<media-time-display></media-time-display>

<!-- 显示当前/总时长 -->
<media-time-display showduration></media-time-display>
<!-- 输出: 1:23 / 5:00 -->

<!-- 显示剩余时间 -->
<media-time-display remaining></media-time-display>
<!-- 输出: -3:37 -->

<!-- 点击切换模式 -->
<media-time-display toggle></media-time-display>
```

## 最佳实践

### 1. 配合 defaultduration 使用

在媒体未加载时显示预估时长：
```html
<media-controller defaultduration="134">
  <video slot="media" src="video.mp4" preload="none"></video>
  <media-time-display showduration></media-time-display>
</media-controller>
```

### 2. 使用等宽字体避免数字跳动

```css
media-time-display,
media-duration-display {
  font-family: 'SF Mono', 'Monaco', 'Inconsolata', 'Fira Code', monospace;
  font-variant-numeric: tabular-nums;
}
```

### 3. 自定义时间显示颜色

```css
media-time-display {
  --media-font-size: 13px;
  --media-text-color: #ffffff;
  --media-font-weight: 400;
}

/* 进度条附近显示不同颜色 */
media-time-display.showduration {
  --media-text-color: rgba(255, 255, 255, 0.7);
}
```

## 踩坑经验

### 坑1：时间格式不正确

**问题**：超过 1 小时的视频，时间显示为 `60:00` 而非 `1:00:00`。

**原因**：默认情况下，只有超过 1 小时才显示小时。

**解决方案**：
```html
<media-time-display showhours></media-time-display>
```

### 坑2：time-display 和 duration-display 不同步

**问题**：分开使用 time-display 和 duration-display 时，两者的更新时间略有差异。

**解决方案**：使用 `showduration` 属性让一个组件同时显示两者：
```html
<media-time-display showduration></media-time-display>
```

### 坑3：toggle 模式下用户困惑

**问题**：用户不知道可以点击切换时间显示模式。

**解决方案**：添加悬停提示：
```css
media-time-display[toggle]:hover {
  cursor: pointer;
  text-decoration: underline;
}
```