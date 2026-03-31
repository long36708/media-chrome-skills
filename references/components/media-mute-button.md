# Media Mute Button

## 组件概述

静音按钮，切换声音开关并显示音量级别。图标会根据音量大小自动变化。

## 音量级别

- 静音（0%）：显示 `off` slot
- 低音量（1-50%）：显示 `low` slot
- 中音量（50-75%）：显示 `medium` slot
- 高音量（75-100%）：显示 `high` slot

## Slots

| Slot | 说明 |
|------|------|
| `off` | 静音状态图标 |
| `low` | 低音量图标 |
| `medium` | 中音量图标 |
| `high` | 高音量图标 |
| `icon` | 单一元素表示所有状态（适合动画过渡） |

## 状态属性

| 属性 | 说明 |
|------|------|
| `mediamuted` | 是否静音 |
| `mediavolume` | 音量值 (0-1) |
| `mediavolumelevel` | 音量级别：`off`/`low`/`medium`/`high` |

## 基础用法

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted></video>
  <media-control-bar>
    <media-mute-button></media-mute-button>
    <media-volume-range></media-volume-range>
  </media-control-bar>
</media-controller>
```

## 最佳实践

### 1. 自定义音量图标

```html
<media-mute-button>
  <span slot="high">🔊</span>
  <span slot="medium">🔉</span>
  <span slot="low">🔈</span>
  <span slot="off">🔇</span>
</media-mute-button>
```

### 2. 使用 icon slot 制作动画

```html
<media-mute-button>
  <span class="volume-icon" slot="icon"></span>
</media-mute-button>

<style>
  .volume-icon {
    display: inline-block;
    width: 24px;
    height: 24px;
    border-radius: 50%;
    background: #666;
    transition: all 0.3s;
  }
  
  media-mute-button[mediavolumelevel="off"] .volume-icon {
    background: #ff4444;
    transform: scale(0.8);
  }
  media-mute-button[mediavolumelevel="low"] .volume-icon {
    background: #ffaa44;
  }
  media-mute-button[mediavolumelevel="medium"] .volume-icon {
    background: #44ff44;
  }
  media-mute-button[mediavolumelevel="high"] .volume-icon {
    background: #44aaff;
  }
</style>
```

### 3. 静音时高亮提示

```css
media-mute-button[mediavolumelevel="off"] {
  --media-icon-color: #ff4444;
}
```

### 4. 配合 volume-range 使用

```html
<media-control-bar>
  <media-mute-button></media-mute-button>
  <media-volume-range></media-volume-range>
</media-control-bar>
```

## 踩坑经验

### 坑1：iOS 上音量控制无效

**问题**：在 iPhone/iPad 上，音量滑块和静音按钮不工作。

**原因**：iOS 不允许 JavaScript 控制硬件音量。

**解决方案**：在 iOS 上隐藏音量控件：
```css
@media (max-width: 768px) {
  media-volume-range {
    display: none;
  }
}
```

### 坑2：初始音量未设置导致无声音

**问题**：用户首次播放时没有声音，但静音按钮没有显示静音状态。

**原因**：浏览器默认音量可能是 0，但 muted 属性为 false。

**解决方案**：明确设置初始音量：
```html
<video slot="media" src="video.mp4" volume="1"></video>
```

### 坑3：mediavolumelevel 属性未触发

**问题**：CSS 选择器基于 `mediavolumelevel` 的样式不生效。

**原因**：`mediavolumelevel` 是计算属性，需要媒体元素先加载。

**解决方案**：使用 `mediamuted` 作为兜底：
```css
media-mute-button[mediamuted],
media-mute-button[mediavolumelevel="off"] {
  --media-icon-color: #ff4444;
}
```