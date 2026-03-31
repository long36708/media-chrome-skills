# Media Control Bar

## 组件概述

控制条容器组件，用于水平排列控制组件。提供内置的弹性布局，当空间不足时自动缩放子组件，当空间充裕时自动扩展 `media-time-range`。

## 基础用法

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted></video>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-time-range></media-time-range>
    <media-mute-button></media-mute-button>
    <media-fullscreen-button></media-fullscreen-button>
  </media-control-bar>
</media-controller>
```

## 核心特性

### 1. 自动弹性布局
- 空间不足时，自动缩放非 time-range 组件
- 空间充裕时，自动扩展 media-time-range 填充剩余空间

### 2. 宽度自动适应
自动扩展到 `media-controller` 的宽度。

## Slots

| Slot | 说明 |
|------|------|
| 默认 | 接受任意控制组件 |

## 最佳实践

### 1. 合理排列控件顺序

推荐的控件排列顺序（左到右）：
```html
<media-control-bar>
  <!-- 左侧：播放控制 -->
  <media-play-button></media-play-button>
  <media-seek-backward-button></media-seek-backward-button>
  <media-seek-forward-button></media-seek-forward-button>
  
  <!-- 中间：进度（自动扩展） -->
  <media-time-display></media-time-display>
  <media-time-range></media-time-range>
  
  <!-- 右侧：音量和功能 -->
  <media-mute-button></media-mute-button>
  <media-volume-range></media-volume-range>
  <media-captions-button></media-captions-button>
  <media-pip-button></media-pip-button>
  <media-fullscreen-button></media-fullscreen-button>
</media-control-bar>
```

### 2. 响应式控件隐藏

在小屏幕上隐藏次要控件：
```html
<media-control-bar>
  <media-play-button></media-play-button>
  <media-time-range></media-time-range>
  <media-fullscreen-button></media-fullscreen-button>
  
  <!-- 大屏幕才显示 -->
  <media-volume-range class="desktop-only"></media-volume-range>
  <media-pip-button class="desktop-only"></media-pip-button>
</media-control-bar>

<style>
  .desktop-only { display: none; }
  media-controller[breakpointmd] .desktop-only { display: contents; }
</style>
```

### 3. 外部控制栏

将控制栏放在 controller 外部：
```html
<div>
  <media-controller id="mc">
    <video slot="media" src="video.mp4" playsinline muted></video>
  </media-controller>
  
  <!-- 外部控制栏，必须设置 mediacontroller 属性 -->
  <media-control-bar style="width: 100%" mediacontroller="mc">
    <media-play-button></media-play-button>
    <media-time-range></media-time-range>
  </media-control-bar>
</div>
```

### 4. 顶部和底部双控制栏

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted></video>
  
  <!-- 顶部控制栏 -->
  <media-control-bar slot="top-chrome">
    <media-text-display>视频标题</media-text-display>
    <media-captions-button></media-captions-button>
  </media-control-bar>
  
  <!-- 底部控制栏 -->
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-time-range></media-time-range>
    <media-fullscreen-button></media-fullscreen-button>
  </media-control-bar>
</media-controller>
```

### 5. 自定义控制栏样式

```css
media-control-bar {
  /* 自定义背景和间距 */
  --media-control-background: rgba(0, 0, 0, 0.7);
  padding: 8px 12px;
  gap: 8px;
  
  /* 自定义圆角 */
  border-radius: 0 0 8px 8px;
}

/* 悬停时显示 */
media-controller:not(:hover) media-control-bar {
  opacity: 0;
  transition: opacity 0.3s;
}
media-controller:hover media-control-bar {
  opacity: 1;
}
```

## 踩坑经验

### 坑1：控制栏不随视频缩放

**问题**：视频宽度变化时，控制栏宽度不跟随。

**解决方案**：
```css
media-control-bar {
  width: 100%;
  box-sizing: border-box;
}
```

### 坑2：time-range 没有自动扩展

**问题**：进度条没有填满剩余空间。

**原因**：time-range 被 `flex-shrink` 或 `width` 限制了。

**解决方案**：
```css
media-time-range {
  flex: 1 1 auto;
  min-width: 0;
}
```

### 坑3：外部控制栏无法控制媒体

**问题**：控制栏放在 controller 外部后点击无效。

**原因**：缺少 `mediacontroller` 属性。

**解决方案**：
```html
<media-controller id="mc">...</media-controller>
<media-control-bar mediacontroller="mc">...</media-control-bar>
```

### 坑4：控件在小屏幕上重叠

**问题**：控件太多，小屏幕上挤在一起或重叠。

**解决方案**：使用断点隐藏次要控件，或减小图标尺寸：
```css
@media (max-width: 576px) {
  media-control-bar {
    --media-control-padding: 4px;
    --media-icon-size: 20px;
  }
}
```

### 坑5：触摸设备上点击不灵敏

**问题**：在移动端，控件的点击区域太小。

**解决方案**：
```css
media-control-bar * {
  min-width: 44px;
  min-height: 44px;
}
```