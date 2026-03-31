# 播放器样式定制

## 自定义图标

通过 slot 替换组件默认图标，推荐使用 SVG。

### 替换播放/暂停图标

```html
<media-play-button>
  <svg slot="play" viewBox="0 0 24 24">
    <path d="M8 5v14l11-7z"/>
  </svg>
  <svg slot="pause" viewBox="0 0 24 24">
    <path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/>
  </svg>
</media-play-button>
```

### 图标 Slot 命名规则

按钮类组件的图标 slot 对应各状态：

| 组件 | Slot 名称 |
|------|-----------|
| `media-play-button` | `play`, `pause`, `icon` |
| `media-mute-button` | `muted`, `unmuted`, `volume-high`, `volume-low`, `volume-off`, `icon` |
| `media-fullscreen-button` | `enter-fullscreen`, `exit-fullscreen`, `icon` |
| `media-pip-button` | `enter-pip`, `exit-pip`, `icon` |
| `media-airplay-button` | `airplay`, `icon` |
| `media-cast-button` | `cast`, `icon` |
| `media-captions-button` | `on`, `off`, `icon` |
| `media-live-button` | `live`, `icon` |
| `media-loop-button` | `on`, `off`, `icon` |
| `media-seek-forward-button` | `seek-forward`, `icon` |
| `media-seek-backward-button` | `seek-backward`, `icon` |

### 自定义图标动画

使用 `icon` slot 传入包含多个状态的单一元素，配合 CSS 实现过渡动画：

```html
<media-play-button>
  <span class="my-icon" slot="icon">
    <span>Play</span>
    <span>Pause</span>
  </span>
</media-play-button>
```

```css
.my-icon {
  font-weight: bold;
  transition: color 0.4s;
}
media-play-button:not([mediapaused]) .my-icon span:first-child,
media-play-button[mediapaused] .my-icon span:last-child {
  display: none;
}
media-play-button:not([mediapaused]) .my-icon {
  color: coral;
}
```

### 图标最佳实践

1. **使用 SVG**：推荐 SVG，高效可缩放
2. **避免硬编码尺寸和颜色**：不设置 `height`、`width`、`fill`，让 Media Chrome 组件通过 CSS 变量控制
3. **使用标准 viewBox**：`viewBox="0 0 24 24"`，便于统一管理尺寸
4. **可使用图标字体**：如 Font Awesome

```html
<link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet"/>
<media-play-button>
  <i slot="play" class="mc-font-icon fa-solid fa-play"></i>
  <i slot="pause" class="mc-font-icon fa-solid fa-pause"></i>
</media-play-button>
```

---

## 基于媒体属性的样式

媒体状态会作为属性添加到组件上，可用 CSS 属性选择器进行条件样式设置。

### 隐藏不可用的控件

```css
/* AirPlay 不可用时隐藏 */
media-airplay-button[mediaairplayunavailable] {
  display: none;
}

/* 无字幕时隐藏 */
media-captions-button:not([mediasubtitleslist]) {
  display: none;
}

/* 音量不可用时隐藏 */
media-volume-range[mediavolumeunavailable] {
  display: none;
}

/* 画中画不可用时隐藏 */
media-pip-button[mediapipunavailable] {
  display: none;
}
```

### 基于播放状态的样式

```css
/* 播放后隐藏横幅 */
media-controller[mediahasplayed] .banner {
  display: none;
}

/* 播放中隐藏居中控件层 */
media-controller:not([mediapaused])[userinactive]::part(centered-layer) {
  opacity: 0;
  transition: opacity 1s;
}

/* 直播流隐藏时间轴 */
media-controller[mediastreamtype=live] media-time-range {
  display: none;
}
```

---

## `::part()` 伪元素样式

对于内部结构较复杂的组件，可通过 CSS `::part()` 直接样式化子部分。

### media-time-range Parts

```css
/* 预览浮层 */
media-time-range::part(preview-box) {
  --media-primary-color: lightseagreen;
  --media-secondary-color: black;
}

/* 进度条 */
media-time-range::part(progress) {
  background: linear-gradient(to right, red, blue);
}
```

### media-controller Parts

```css
/* 居中图层（可用于自定义叠加层） */
media-controller::part(centered-layer) {
  background: rgba(0, 0, 0, 0.25);
  opacity: 1;
  transition: opacity 0.25s;
}
```

> 各组件的完整 parts 列表参见对应组件文档。

---

## 全局调色板

使用两个核心调色板变量快速统一所有组件样式：

```css
media-controller {
  /* 前景色（图标、文本、进度条等默认来源） */
  --media-primary-color: lightpink;
  /* 背景色（控件背景等默认来源） */
  --media-secondary-color: rgb(27 54 93 / 0.85);
}
```

**优先级关系：**
- `--media-icon-color` 等具体变量 > `--media-primary-color`
- `--media-control-background` > `--media-secondary-color`
- 未设置的变量会回退到对应的调色板变量

```css
media-controller {
  --media-primary-color: #0078ff;
  --media-secondary-color: rgba(20, 20, 30, 0.7);
  /* 覆盖特定控件 */
  --media-control-hover-background: rgba(50, 50, 60, 0.9);
}
```

---

## 容器组件内置样式

### media-control-bar

`<media-control-bar>` 提供：
- 水平 Flex 布局
- `<media-time-range>` 自动扩展填充剩余空间
- 控件根据可用空间自动缩放
- 自适应宽度（配合 media-controller 使用时自动撑满）

### media-controller Slot 样式

```css
/* 顶部区域控件样式 */
media-controller [slot="top-chrome"] {
  --media-control-padding: 5px;
}

/* 居中区域控件样式 */
media-controller [slot="centered-chrome"] {
  border-radius: 50%;
  --media-control-padding: 2px;
  --media-control-height: 40px;
}
```

---

## 参考资源

- 完整 CSS 变量列表：`references/css-variables.md`
- 组件清单与图标 slot：`references/components-catalog.md`
- 响应式设计：`references/responsive-design.md`
- 主题系统：`references/themes.md`
