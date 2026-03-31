# Media Cast Button

## 概述

`<media-cast-button>` 用于调出 Chromecast 菜单，选择 Chromecast 设备进行播放，或在已投屏时停止投射。

> **要求：** 需要 [`<castable-video>`](https://github.com/muxinc/castable-video) 元素或自定义实现 `CastableMedia` 接口的媒体元素（如 [`<mux-video>`](https://github.com/muxinc/elements/tree/main/packages/mux-video)）。
>
> **注意：** Google Cast 仅在 Chromium 浏览器中可用。

## 基本用法

```html
<media-controller>
  <castable-video
    playsinline muted crossorigin
    slot="media"
    src="https://example.com/video.mp4"
  ></castable-video>
  <media-cast-button></media-cast-button>
</media-controller>
```

需要安装 `castable-video` 依赖：
```bash
npm install castable-video
```

## 自定义图标

双状态图标（进入/退出 Cast）：

```html
<media-cast-button>
  <span slot="enter">Cast</span>
  <span slot="exit">Exit</span>
</media-cast-button>
```

单图标模式（适合动画过渡）：

```html
<media-cast-button>
  <span class="my-icon" slot="icon">[ ]</span>
</media-cast-button>
```

```css
.my-icon {
  border-radius: 4px;
  outline: 2px solid #fff;
  padding: 0 6px;
  transition: all .4s;
}

media-cast-button[mediaiscasting] .my-icon {
  outline: 2px solid green;
  color: green;
}
```

## 状态属性（只读）

| 属性 | 类型 | 说明 |
|------|------|------|
| `mediaiscasting` | `boolean` | 是否正在投射 |
| `mediacastunavailable` | `'unavailable' \| 'unsupported'` | 投射不可用状态 |

## Slots

| Slot | 说明 |
|------|------|
| `icon` | 按钮图标容器 |
| `enter` | 非 Cast 状态时显示 |
| `exit` | Cast 状态时显示 |
| `tooltip` | tooltip 容器 |
| `tooltip-enter` | 非 Cast 状态的 tooltip 文本 |
| `tooltip-exit` | Cast 状态的 tooltip 文本 |

## 事件

| 事件 | 说明 |
|------|------|
| `mediaentercastrequest` | 非 Cast 状态下点击时触发，请求开始投射 |
| `mediaexitcastrequest` | Cast 状态下点击时触发，请求停止投射 |

> **与 AirPlay 的区别：** Cast 按钮根据当前状态派发不同的事件，而 AirPlay 按钮只派发一个 `mediaairplayrequest`。

## 样式

### 隐藏不可用状态

```css
media-cast-button[mediacastunavailable] {
  display: none;
}
```

### 投射中高亮

```css
media-cast-button[mediaiscasting] {
  --media-control-background: blue;
}
```

## 最佳实践

1. **使用正确的媒体元素：** 必须使用 `castable-video` 或实现了 `CastableMedia` 接口的元素，普通的 `<video>` 不支持 Cast
2. **提供视觉反馈：** Cast 过程可能需要时间，建议通过 CSS 动画提供加载状态反馈
3. **处理不可用状态：** 在非 Chromium 浏览器中妥善隐藏或禁用按钮

## 踩坑经验

1. **需要额外依赖：** 不能用原生 `<video>`，必须安装 `castable-video` 或使用 `mux-video`，否则 Cast 功能完全不可用
2. **Chromium 限制：** Google Cast SDK 仅在 Chromium 浏览器中可用，Firefox/Safari 用户无法使用
3. **双事件设计：** Cast 按钮根据状态派发不同事件（`mediaentercastrequest` vs `mediaexitcastrequest`），在自定义处理逻辑时需要同时监听两个事件
4. **exit 图标不同：** 默认的 exit 图标额外包含一个填充框，设计自定义图标时注意区分
