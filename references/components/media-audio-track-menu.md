# Media Audio Track Menu

## 概述

`<media-audio-track-menu>` 是一个音频轨道选择菜单，允许用户在多音轨之间切换。

> **重要：** 菜单组件需要额外导入：
> ```js
> import "media-chrome";
> import "media-chrome/menu";
> ```

## 基本用法

### 默认用法（自动锚点）

```html
<media-controller>
  <mux-video
    playsinline crossorigin
    slot="media"
    playback-id="YOUR_PLAYBACK_ID"
  ></mux-video>
  <media-audio-track-menu hidden anchor="auto"></media-audio-track-menu>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-audio-track-menu-button></media-audio-track-menu-button>
  </media-control-bar>
</media-controller>
```

### 显式链接

```html
<media-audio-track-menu hidden id="menu1" anchor="menu-button1"></media-audio-track-menu>
<media-control-bar>
  <media-play-button></media-play-button>
  <media-audio-track-menu-button id="menu-button1" invoketarget="menu1"></media-audio-track-menu-button>
</media-control-bar>
```

## 状态属性（只读）

| 属性 | 类型 | 说明 |
|------|------|------|
| `mediaaudiotracklist` | `string` | 音轨列表（JSON 字符串） |
| `mediaaudiotrackenabled` | `string` | 当前启用的音轨 ID |
| `mediaaudiotrackunavailable` | `string` | 音轨不可用状态 |

## Slots

| Slot | 说明 |
|------|------|
| （默认） | 菜单项内容 |
| `header` | 菜单顶部显示的元素 |
| `checked-indicator` | 选中指示器图标 |
| `back-icon` | 返回按钮图标 |
| `title` | 菜单标题 |

## 事件

| 事件 | 说明 |
|------|------|
| `change` | 菜单项变更时触发 |
| `mediaaudiotrackrequest` | 选择音轨时触发，`detail` 为音轨 ID（composed, bubbles） |

## 样式

菜单继承 `MediaChromeMenu` 的所有 CSS 自定义属性，主要属性：

| CSS 变量 | 默认值 | 说明 |
|----------|--------|------|
| `--media-menu-max-height` | `300px` | 菜单最大高度 |
| `--media-menu-background` | `var(--media-control-background)` | 菜单背景 |
| `--media-menu-border-radius` | - | 菜单圆角 |
| `--media-menu-item-checked-background` | `rgb(255 255 255 / .2)` | 选中项背景 |
| `--media-menu-item-checked-indicator-display` | `none` | 选中指示器（默认隐藏） |

## 最佳实践

1. **显示选中指示器：** 建议设置 `--media-menu-item-checked-indicator-display` 为可见值，帮助用户识别当前选中的音轨
2. **处理空列表：** 当视频只有一个音轨时，建议隐藏音轨菜单按钮
3. **anchor="auto"：** 推荐使用自动锚点模式，简化代码

## 踩坑经验

1. **必须导入 menu 模块：** 忘记 `import "media-chrome/menu"` 会导致菜单组件完全不可用，控制台也不会报错
2. **需要支持多音轨的媒体源：** 普通 `<video>` 标签通常只有一个音轨，需要使用 `<mux-video>` 或 HLS 源才能提供多音轨切换
3. **音轨自动排序：** 音轨列表按 ID 数字排序，如果你需要自定义排序，需要自行处理
4. **防重复渲染：** 组件内部使用 JSON 字符串比较避免重复渲染，不需要手动优化
5. **radio 类型菜单项：** 音轨菜单使用 radio 类型，支持单选模式
