# Media Controller

## 组件概述

`<media-controller>` 是 Media Chrome 的核心控制器组件，负责管理媒体状态和事件分发。它充当媒体元素（video/audio）与控制组件之间的桥梁，提供内置的布局和尺寸管理。

## 核心功能

- 管理所有媒体状态（播放、暂停、音量、时间等）
- 在控件和媒体元素间分发事件
- 提供键盘快捷键支持
- 自动隐藏控件（autohide）
- 响应式断点支持
- 全屏管理

## 属性

### 基础属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `audio` | boolean | false | 标记为音频播放器，禁用视频布局 slot |
| `autohide` | number | 2 | 自动隐藏控件的秒数，-1 禁用 |
| `autohideovercontrols` | boolean | false | 悬停在控件上也自动隐藏 |
| `lang` | string | 浏览器语言 | UI 语言 |
| `defaultsubtitles` | boolean | false | 默认开启字幕 |
| `defaultduration` | number | - | 预设时长（秒），用于不预加载时显示 |
| `defaultstreamtype` | string | - | 预设流类型：`live` 或 `on-demand` |

### 键盘快捷键属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `nohotkeys` | boolean | false | 禁用所有快捷键 |
| `hotkeys` | string | - | 禁用特定快捷键，如 `nospace noarrowleft` |
| `keyboardforwardseekoffset` | number | 10 | 快进偏移量（秒） |
| `keyboardbackwardseekoffset` | number | 10 | 快退偏移量（秒） |
| `gesturesdisabled` | boolean | false | 禁用手势（如点击播放/暂停） |

### 直播流属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `liveedgeoffset` | number | 10 | 直播边缘偏移量（秒） |
| `seektoliveoffset` | number | liveedgeoffset | 跳转到直播的偏移量 |
| `noautoseektolive` | boolean | false | 禁用取消暂停时自动跳转到直播 |

### 布局属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `breakpoints` | string | `sm:384 md:576 lg:768 xl:960` | 响应式断点配置 |
| `fullscreenelement` | string | - | 全屏目标元素的 id |

## Slots

| Slot | 必需 | 说明 |
|------|------|------|
| `media` | 是 | 媒体元素（video/audio/其他） |
| `poster` | 否 | 封面图片 |
| 默认 | 否 | 底部控件区域（bottom-chrome） |
| `top-chrome` | 否 | 顶部控件区域 |
| `centered-chrome` | 否 | 居中控件区域 |
| `middle-chrome` | 否 | 中间区域（位于视频内容上方） |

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

## 最佳实践

### 1. 防止布局偏移

始终为视频播放器设置明确的尺寸，避免加载时的布局抖动：

```css
media-controller:not([audio]) {
  display: block;
  max-width: 960px;
  aspect-ratio: 16 / 9;
  background: #000;
}
```

### 2. 使用 defaultduration 避免预加载

当已知视频时长时，可以避免预加载：

```html
<media-controller defaultduration="134">
  <video slot="media" src="video.mp4" preload="none"></video>
  <media-time-display showduration></media-time-display>
</media-controller>
```

### 3. 自定义全屏目标

将整个播放器区域（包括侧边栏）一起全屏：

```html
<div id="player-wrapper">
  <media-controller fullscreenelement="player-wrapper">
    <video slot="media" src="video.mp4"></video>
  </media-controller>
  <div class="sidebar">侧边栏内容</div>
</div>
```

### 4. 响应式控件布局

使用断点在不同屏幕尺寸下显示/隐藏控件：

```css
/* 小屏幕隐藏次要控件 */
media-controller .desktop-only {
  display: none;
}

/* 中等屏幕以上显示 */
media-controller[breakpointmd] .desktop-only {
  display: block;
}

/* 大屏幕隐藏移动端控件 */
media-controller[breakpointmd] .mobile-only {
  display: none;
}
```

### 5. 音频播放器模式

```html
<media-controller audio>
  <audio slot="media" src="audio.mp3"></audio>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-time-range></media-time-range>
    <media-time-display showduration></media-time-display>
    <media-volume-range></media-volume-range>
  </media-control-bar>
</media-controller>
```

### 6. 外部控件关联

当控件不在 controller 内部时：

```html
<media-controller id="my-player">
  <video slot="media" src="video.mp4"></video>
</media-controller>

<!-- 外部控制栏 -->
<media-control-bar mediacontroller="my-player">
  <media-play-button></media-play-button>
  <media-time-range></media-time-range>
</media-control-bar>
```

## 踩坑经验

### 坑1：缺少 slot="media" 导致控件失效

**问题**：所有控件点击无响应，媒体不播放。

**原因**：媒体元素没有设置 `slot="media"` 属性。

**解决方案**：
```html
<!-- 错误 -->
<media-controller>
  <video src="video.mp4"></video>
</media-controller>

<!-- 正确 -->
<media-controller>
  <video slot="media" src="video.mp4"></video>
</media-controller>
```

### 坑2：autohide 导致控件消失无法操作

**问题**：鼠标移到控件上后，控件仍然自动隐藏。

**原因**：某些场景下 autohide 行为不符合预期。

**解决方案**：
```html
<!-- 延长自动隐藏时间 -->
<media-controller autohide="5">

<!-- 或完全禁用 -->
<media-controller autohide="-1">
```

### 坑3：iOS 自动全屏问题

**问题**：在 iOS Safari 上，点击播放后视频自动进入全屏。

**解决方案**：
```html
<video slot="media" src="video.mp4" playsinline webkit-playsinline></video>
```

### 坑4：键盘快捷键与页面冲突

**问题**：空格键、方向键同时触发播放器控制和页面滚动。

**解决方案**：
```html
<!-- 禁用特定快捷键 -->
<media-controller hotkeys="nospace noarrowleft noarrowright">

<!-- 或禁用所有快捷键 -->
<media-controller nohotkeys>
```

### 坑5：直播流取消暂停后自动跳到直播

**问题**：用户暂停直播后想回顾之前的内容，但取消暂停后自动跳回直播点。

**解决方案**：
```html
<media-controller noautoseektolive>
  <video slot="media" src="live.m3u8"></video>
</media-controller>
```

### 坑6：fullscreenelement 全屏后背景不是黑色

**问题**：全屏后，wrapper 的背景是白色，视频两侧有白边。

**解决方案**：
```css
#player-wrapper:fullscreen {
  background: #000;
}
```

## 键盘快捷键

| 按键 | 功能 | 禁用名称 |
|------|------|----------|
| `Space` / `K` | 播放/暂停 | `nospace` / `nok` |
| `M` | 静音 | `nom` |
| `F` | 全屏 | `nof` |
| `C` | 字幕 | `noc` |
| `P` | 画中画 | `nop` |
| `←` / `J` | 快退 | `noarrowleft` / `noj` |
| `→` / `L` | 快进 | `noarrowright` / `nol` |
| `↑` | 音量增加 | `noarrowup` |
| `↓` | 音量减少 | `noarrowdown` |
| `<` | 减速播放 | `no<` |
| `>` | 加速播放 | `no>` |
| `Shift + /` | 显示快捷键帮助 | `noshift+/` |

## 状态属性（只读）

| 属性 | 说明 |
|------|------|
| `mediapaused` | 是否暂停 |
| `mediamuted` | 是否静音 |
| `mediavolume` | 音量值（0-1） |
| `mediatime` | 当前播放时间 |
| `mediaduration` | 媒体总时长 |
| `mediabuffered` | 缓冲进度 |
| `mediaplaybackrate` | 播放速率 |
| `mediaisfullscreen` | 是否全屏 |
| `medialoading` | 是否正在加载 |
| `mediahasplayed` | 是否已开始播放过 |
| `mediaended` | 是否已结束 |
| `mediastreamtype` | 流类型（live/on-demand） |
| `mediacurrenttime` | 当前时间 |