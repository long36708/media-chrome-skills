# API 快速参考

## 组件列表

### 容器组件
- `<media-controller>` - 核心控制器
- `<media-control-bar>` - 控件条容器

### 按钮组件
- `<media-play-button>` - 播放/暂停
- `<media-mute-button>` - 静音
- `<media-fullscreen-button>` - 全屏
- `<media-pip-button>` - 画中画
- `<media-airplay-button>` - AirPlay
- `<media-cast-button>` - Chromecast
- `<media-captions-button>` - 字幕
- `<media-loop-button>` - 循环
- `<media-playback-rate-button>` - 播放速率
- `<media-seek-forward-button>` - 快进
- `<media-seek-backward-button>` - 快退
- `<media-live-button>` - 直播

### 滑块组件
- `<media-time-range>` - 时间轴
- `<media-volume-range>` - 音量

### 显示组件
- `<media-time-display>` - 时间显示
- `<media-duration-display>` - 时长显示
- `<media-text-display>` - 文本显示
- `<media-poster-image>` - 封面图片
- `<media-loading-indicator>` - 加载指示器
- `<media-preview-thumbnail>` - 预览缩略图
- `<media-preview-time-display>` - 预览时间
- `<media-preview-chapter-display>` - 预览章节

### 菜单组件
- `<media-settings-menu>` - 设置菜单
- `<media-settings-menu-item>` - 菜单项
- `<media-captions-menu>` - 字幕菜单
- `<media-rendition-menu>` - 画质菜单
- `<media-audio-track-menu>` - 音轨菜单
- `<media-playback-rate-menu>` - 速率菜单

---

## 常用属性

### media-controller 属性

| 属性 | 值 | 说明 |
|------|-----|------|
| `audio` | boolean | 音频播放器模式 |
| `autohide` | number | 自动隐藏秒数 |
| `defaultsubtitles` | boolean | 默认显示字幕 |
| `nohotkeys` | boolean | 禁用快捷键 |
| `hotkeys` | string | 禁用特定快捷键 |
| `breakpoints` | string | 响应式断点 |
| `lang` | string | UI 语言 |

### 状态属性（只读）

| 属性 | 说明 |
|------|------|
| `mediapaused` | 是否暂停 |
| `mediamuted` | 是否静音 |
| `mediavolume` | 音量 (0-1) |
| `mediatime` | 当前时间 |
| `mediaduration` | 总时长 |
| `mediaisfullscreen` | 是否全屏 |
| `medialoading` | 是否加载中 |

### 不可用属性

| 属性 | 说明 |
|------|------|
| `mediaairplayunavailable` | AirPlay 不可用 |
| `mediacastunavailable` | Cast 不可用 |
| `mediapipunavailable` | 画中画不可用 |
| `mediafullscreenunavailable` | 全屏不可用 |
| `mediavolumeunavailable` | 音量控制不可用 |

---

## 常用事件

### 请求事件

| 事件 | 说明 |
|------|------|
| `mediaplayrequest` | 请求播放 |
| `mediapauserequest` | 请求暂停 |
| `mediamuterequest` | 请求静音 |
| `mediaseekrequest` | 请求跳转 |
| `mediavolumerequest` | 请求音量变化 |
| `mediafullscreenrequest` | 请求全屏 |

### 状态变更事件

| 事件 | 说明 |
|------|------|
| `mediapausedchange` | 暂停状态变化 |
| `mediavolumechange` | 音量变化 |
| `mediatimeupdate` | 时间更新 |
| `mediadurationchange` | 时长变化 |
| `mediafullscreenchange` | 全屏状态变化 |

---

## 常用 CSS 变量

### 颜色
- `--media-primary-color` - 主色调
- `--media-secondary-color` - 次要颜色
- `--media-text-color` - 文本颜色
- `--media-icon-color` - 图标颜色

### 控件
- `--media-control-background` - 控件背景
- `--media-control-hover-background` - 悬停背景
- `--media-control-height` - 控件高度
- `--media-control-padding` - 控件内边距

### 时间轴
- `--media-range-track-height` - 轨道高度
- `--media-range-thumb-width` - 滑块宽度
- `--media-range-track-fill-color` - 进度颜色

---

## 键盘快捷键

| 按键 | 功能 |
|------|------|
| Space/K | 播放/暂停 |
| M | 静音 |
| F | 全屏 |
| C | 字幕 |
| P | 画中画 |
| ←/→ | 快退/快进 10s |
| ↑/↓ | 音量增/减 |
| </> | 播放速率 |

---

## 示例代码

### 基础播放器

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-mute-button></media-mute-button>
    <media-time-range></media-time-range>
    <media-fullscreen-button></media-fullscreen-button>
  </media-control-bar>
</media-controller>
```

### HLS 播放器

```html
<script type="module" src="https://cdn.jsdelivr.net/npm/hls-video-element@1.1/+esm"></script>

<media-controller>
  <hls-video slot="media" src="playlist.m3u8"></hls-video>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-time-range></media-time-range>
  </media-control-bar>
</media-controller>
```

### 响应式隐藏

```css
/* 隐藏不可用功能 */
media-pip-button[mediapipunavailable] {
  display: none;
}

/* 小屏幕隐藏音量滑块 */
@media (max-width: 640px) {
  media-volume-range {
    display: none;
  }
}
```
