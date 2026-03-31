# Media Captions Menu

## 概述

`<media-captions-menu>` 是一个字幕/副标题选择菜单，允许用户选择或关闭字幕轨道。

> **重要：** 菜单组件需要额外导入：
> ```js
> import "media-chrome";
> import "media-chrome/menu";
> ```

## 基本用法

### 默认用法（自动锚点）

```html
<media-controller defaultsubtitles>
  <video
    playsinline muted crossorigin
    slot="media"
    src="https://example.com/video.mp4"
  >
    <track label="English" kind="captions" srclang="en" src="en-cc.vtt" />
    <track label="中文" kind="subtitles" srclang="zh" src="zh-cc.vtt" />
  </video>
  <media-captions-menu hidden anchor="auto"></media-captions-menu>
  <media-captions-menu-button></media-captions-menu-button>
</media-controller>
```

### 显式链接

```html
<media-captions-menu hidden id="menu1" anchor="menu-button1"></media-captions-menu>
<media-captions-menu-button id="menu-button1" invoketarget="menu1"></media-captions-menu-button>
```

### 自定义按钮内容

```html
<media-captions-menu-button>
  <span slot="on"><b><u>CC</u></b></span>
  <span slot="off">CC</span>
</media-captions-menu-button>
```

## 状态属性（只读）

| 属性 | 类型 | 说明 |
|------|------|------|
| `mediasubtitleslist` | `string` | 字幕/副标题列表（序列化字符串） |
| `mediasubtitlesshowing` | `string` | 当前显示的字幕（序列化字符串） |

## Slots

| Slot | 说明 |
|------|------|
| （默认） | 菜单项内容 |
| `header` | 菜单顶部显示的元素 |
| `checked-indicator` | 选中指示器图标 |
| `captions-indicator` | CC 闭路字幕指示器图标 |
| `back-icon` | 返回按钮图标 |
| `title` | 菜单标题 |

## Shadow Parts

| Part | 说明 |
|------|------|
| `captions-indicator` / `indicator` | CC 图标 SVG |

## 事件

| 事件 | 说明 |
|------|------|
| `change` | 菜单项变更时触发 |
| `mediashowsubtitlesrequest` | 显示字幕请求，`detail` 为格式化的字幕对象字符串（composed, bubbles） |
| `mediadisablesubtitlesrequest` | 禁用字幕请求，`detail` 为当前显示的字幕数组（composed, bubbles） |

## 样式

菜单继承 `MediaChromeMenu` 的所有 CSS 自定义属性。

## 最佳实践

1. **始终提供 "Off" 选项：** 组件自动包含 "Off" 选项，确保用户可以关闭字幕
2. **区分 captions 和 subtitles：** 只有 `kind="captions"` 的轨道会显示 CC 指示器图标
3. **使用 defaultsubtitles：** 如果希望默认开启字幕，在 `<media-controller>` 上设置 `defaultsubtitles` 属性
4. **VTT 文件：** 确保字幕文件使用正确的 WebVTT 格式

## 踩坑经验

1. **先禁后启逻辑：** 切换字幕时，组件会先禁用当前选中字幕，再启用新选中的字幕。如果媒体元素不支持此逻辑，可能导致短暂无字幕状态
2. **防状态回环：** 组件内部通过 `localStateChange` 检查避免因媒体状态变化导致的重复请求，自定义处理时也应注意
3. **crossorigin 必须设置：** 字幕跨域加载需要视频元素设置 `crossorigin` 属性
4. **kind 属性影响 CC 图标：** 只有 `kind="captions"` 的轨道才会显示 CC 指示器，`kind="subtitles"` 不会
5. **格式化函数：** 字幕对象通过 `formatTextTrackObj()` 格式化为字符串值，了解此格式有助于自定义处理
