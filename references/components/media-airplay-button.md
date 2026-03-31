# Media AirPlay Button

## 概述

`<media-airplay-button>` 用于调出 AirPlay 菜单并选择 AirPlay 播放设备。按钮会根据 AirPlay 支持的可用性自动更新显示状态。

> **注意：** AirPlay 仅在 Safari 浏览器中可用，其他浏览器会显示为不可用状态。

## 基本用法

```html
<media-controller>
  <video
    playsinline muted crossorigin
    slot="media"
    src="https://example.com/video.mp4"
  ></video>
  <media-airplay-button></media-airplay-button>
</media-controller>
```

## 自定义图标

使用 slot 替换默认图标：

```html
<media-airplay-button>
  <span slot="icon">AIRPLAY</span>
</media-airplay-button>
```

双状态图标（进入/退出 AirPlay）：

```html
<media-airplay-button>
  <span slot="enter">▶ 投屏</span>
  <span slot="exit">⏹ 停止</span>
</media-airplay-button>
```

## 自定义 Tooltip

```html
<media-airplay-button>
  <span slot="tooltip-enter">开始 AirPlay</span>
  <span slot="tooltip-exit">停止 AirPlay</span>
</media-airplay-button>
```

## 状态属性（只读）

| 属性 | 类型 | 说明 |
|------|------|------|
| `mediaisairplaying` | `boolean` | 是否正在 AirPlay 中 |
| `mediaairplayunavailable` | `'unavailable' \| 'unsupported'` | AirPlay 不可用状态 |

## Slots

| Slot | 说明 |
|------|------|
| `icon` | 按钮图标容器 |
| `enter` | 非 AirPlay 状态时显示 |
| `exit` | AirPlay 状态时显示 |
| `tooltip` | tooltip 容器 |
| `tooltip-enter` | 非 AirPlay 状态的 tooltip 文本 |
| `tooltip-exit` | AirPlay 状态的 tooltip 文本 |

## 事件

| 事件 | 说明 |
|------|------|
| `mediaairplayrequest` | 点击按钮时触发，请求开始/停止 AirPlay |

## 样式

### 根据可用性隐藏按钮

```css
media-airplay-button[mediaairplayunavailable] {
  display: none;
}
```

### 聚焦 AirPlay 状态的样式

```css
media-airplay-button[mediaisairplaying] {
  --media-control-background: blue;
}
```

## 最佳实践

1. **优雅降级：** 在非 Safari 浏览器中，通过 CSS 隐藏按钮或使用 `mediaairplayunavailable` 属性提供替代方案
2. **tooltip 位置：** 如果按钮放在底部控制栏，建议设置 `tooltipplacement="top"`
3. **图标一致性：** 如果自定义图标，建议同时提供 `enter` 和 `exit` 两种状态的图标

## 踩坑经验

1. **AirPlay 仅 Safari 可用：** Chrome/Firefox 会将 `mediaairplayunavailable` 设为 `unsupported`，需要处理这种场景
2. **不可用 ≠ 不支持：** `unavailable` 表示设备不支持 AirPlay，`unsupported` 表示浏览器不支持
3. **aria-label 自动更新：** 组件会根据状态自动切换 aria-label，不需要手动处理无障碍
