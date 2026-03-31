# Media Loop Button

## 概述

`<media-loop-button>` 切换媒体循环播放状态。启用后，媒体播放完毕会自动重新开始。该组件专门设计用于嵌入 `<media-context-menu>` 中作为播放选项。

## 基本用法

通常作为 `<media-context-menu>` 的子项使用：

```html
<media-controller>
  <video
    playsinline muted crossorigin
    slot="media"
    src="https://example.com/video.mp4"
  ></video>

  <media-context-menu>
    <media-context-menu-item>
      <media-loop-button></media-loop-button>
    </media-context-menu-item>
  </media-context-menu>
</media-controller>
```

## 状态属性（只读）

| 属性 | 类型 | 说明 |
|------|------|------|
| `medialoop` | `boolean` | 是否启用循环播放 |

## Slots

| Slot | 说明 |
|------|------|
| `tooltip` | tooltip 容器 |
| `tooltip-content` | tooltip 文本内容 |

## Shadow Parts

| Part | 说明 |
|------|------|
| `checked-indicator` / `indicator` | 选中指示器 SVG（勾选图标） |

## 事件

| 事件 | 说明 |
|------|------|
| `medialooprequest` | 点击时触发，`detail` 为取反后的 looping 布尔值（composed, bubbles） |

## 样式

### 循环激活状态

```css
media-loop-button[medialoop] {
  color: var(--media-button-active-color, #1e90ff);
}

media-loop-button:not([medialoop]) {
  opacity: 0.6;
}
```

### 调整选中指示器

通过 `::part(checked-indicator)` 选择器自定义勾选图标样式。

## 最佳实践

1. **用于右键菜单：** 该组件设计用于 `<media-context-menu>` 内部，不建议直接放在 `<media-control-bar>` 中
2. **与其他选项组合：** 可以和 `<media-playback-rate-button>` 等组件一起放入右键菜单
3. **提供视觉状态：** 利用 `[medialoop]` 属性变化提供清晰的开/关状态反馈

## 踩坑经验

1. **不适合控制栏：** 该组件的布局（Grid + 勾选指示器）是为右键菜单设计的，直接放在控制栏中视觉效果不佳
2. **aria-checked 自动管理：** 组件会自动设置 `aria-checked` 属性，不需要手动处理
3. **事件 detail 是取反值：** `medialooprequest` 的 `detail` 是切换后的值（当前是 true 则发 false），不是当前状态值
4. **文本而非图标：** 默认显示的是翻译后的 "Loop" 文本而非 SVG 图标，与其他按钮风格不同
