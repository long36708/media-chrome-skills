# Media Playback Rate Menu

## 概述

`<media-playback-rate-menu>` 是一个播放速率选择菜单，允许用户选择不同的播放速度。

> **重要：** 菜单组件需要额外导入：
> ```js
> import "media-chrome";
> import "media-chrome/menu";
> ```

## 基本用法

### 默认用法（自动锚点）

```html
<media-controller>
  <video
    slot="media"
    src="https://example.com/video.mp4"
    playsinline muted
  ></video>
  <media-playback-rate-menu hidden anchor="auto"></media-playback-rate-menu>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-playback-rate-menu-button></media-playback-rate-menu-button>
  </media-control-bar>
</media-controller>
```

### 显式链接

```html
<media-playback-rate-menu hidden id="menu1" anchor="menu-button1"></media-playback-rate-menu>
<media-control-bar>
  <media-play-button></media-play-button>
  <media-playback-rate-menu-button id="menu-button1" invoketarget="menu1"></media-playback-rate-menu-button>
</media-control-bar>
```

### 自定义速率列表

```html
<media-playback-rate-menu rates="0.5 1 1.5 2" hidden anchor="auto"></media-playback-rate-menu>
```

## 可配置属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `rates` | `string` | `"1 1.2 1.5 1.7 2"` | 自定义播放速率列表，空格分隔 |

## 状态属性（只读）

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `mediaplaybackrate` | `number` | `1` | 当前播放速率 |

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
| `mediaplaybackraterequest` | 选择速率时触发，`detail` 为速率字符串（composed, bubbles） |

## 样式

### 水平布局（推荐）

```css
media-playback-rate-menu {
  --media-menu-layout: row;
}
```

菜单继承 `MediaChromeMenu` 的所有 CSS 自定义属性。

## 最佳实践

1. **合理设置速率范围：** 默认的 `[1, 1.2, 1.5, 1.7, 2]` 适合大多数场景，语言学习类应用可加入 `0.5` 或 `0.75`
2. **水平布局：** 速率菜单推荐使用 `--media-menu-layout: row` 水平排列，比垂直列表更直观
3. **使用 AttributeTokenList：** `rates` 属性支持空格分隔字符串和数组两种格式

## 踩坑经验

1. **默认速率始终为 1：** 无论当前视频实际播放速率如何，组件的默认值都是 `1`，如果视频在其他地方被设置了不同速率，可能需要在控制器层面处理
2. **当前速率自动添加：** 如果当前播放速率不在 `rates` 列表中（且 > 0），会自动添加到列表中显示为选中状态。这个行为可能导致菜单项数量不确定
3. **React 19+ 兼容：** setter 特意支持 string 类型的空格分隔值（如 `"1 2 3"`），为 React 19+ 兼容而设计
4. **构造器渲染：** 组件在构造器中即调用渲染方法，因为初始速率列表在构造时就可用
5. **排序始终升序：** 速率始终按升序排列，无论输入顺序如何
6. **rates 格式注意：** 使用空格分隔的字符串格式时，确保每个数字有效且 > 0
