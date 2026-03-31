# Media Rendition Menu

## 概述

`<media-rendition-menu>` 是一个画质（清晰度）选择菜单，允许用户在不同视频画质之间切换。始终包含一个 "Auto" 自动选项。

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
  <media-rendition-menu hidden anchor="auto"></media-rendition-menu>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-rendition-menu-button></media-rendition-menu-button>
  </media-control-bar>
</media-controller>
```

### 显式链接

```html
<media-rendition-menu hidden id="menu1" anchor="menu-button1"></media-rendition-menu>
<media-control-bar>
  <media-play-button></media-play-button>
  <media-rendition-menu-button id="menu-button1" invoketarget="menu1"></media-rendition-menu-button>
</media-control-bar>
```

## 状态属性（只读）

| 属性 | 类型 | 说明 |
|------|------|------|
| `mediarenditionlist` | `string` | 画质列表（JSON 字符串，含 width/height/bitrate/id） |
| `mediarenditionselected` | `string` | 选中的画质 ID |
| `mediarenditionunavailable` | `string` | 画质不可用状态 |
| `mediaheight` | `number` | 当前视频高度 |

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
| `mediarenditionrequest` | 选择画质时触发，`detail` 为画质 ID 或 `"auto"`（composed, bubbles） |

## 静态方法

| 方法 | 说明 |
|------|------|
| `formatRendition(rendition, {showBitrate})` | 格式化画质文本（如 "1080p" 或 "1080p (4 Mbps)"） |
| `compareRendition(a, b)` | 排序比较函数（先按高度降序，再按码率降序） |

## 样式

菜单继承 `MediaChromeMenu` 的所有 CSS 自定义属性。

## 最佳实践

1. **Auto 选项是默认的：** 组件自动添加 "Auto" 选项并放在列表末尾，选中时显示当前画质详情
2. **码率智能显示：** 当同一高度存在不同码率时，自动显示码率信息（如 "1080p (4 Mbps)"），否则只显示高度
3. **处理单画质场景：** 当视频只有一个画质时，建议隐藏画质菜单按钮

## 踩坑经验

1. **需要支持多画质的媒体源：** 普通 `<video>` 标签的 MP4 文件只有一个画质，需要使用 HLS/DASH 流或 `<mux-video>` 才能提供画质切换
2. **Auto 选项的特殊行为：** Auto 选中时，显示内容会随实际播放画质动态变化（显示当前实际分辨率），这不是 bug
3. **selected 不在列表中序列化：** 源码注释说明 `selected` 属性不在画质列表中序列化，因为每次选择都会导致重新渲染
4. **排序固定：** 画质列表按高度降序排列，相同高度按码率降序排列，无法自定义排序
5. **mediaheight 触发重渲染：** 当前视频高度变化也会触发重新渲染，用于更新 Auto 项显示的分辨率
6. **必须导入 menu 模块：** 与所有菜单组件一样，需要 `import "media-chrome/menu"`
