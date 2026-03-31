# Media Chrome 组件清单

## 容器组件

| 组件 | 说明 | 关键属性 |
|------|------|----------|
| `<media-controller>` | 核心控制器，管理所有媒体状态和事件 | `audio`, `hotkeys`, `defaultsubtitles`, `breakpoints`, `keyboardforwardseekoffset`, `keyboardbackwardseekoffset`, `defaultstreamtype` |
| `<media-control-bar>` | 控制条容器，水平排列控件，自动布局 | - |

## 按钮类组件

| 组件 | 说明 | 关键属性 | Slot |
|------|------|----------|------|
| `<media-play-button>` | 播放/暂停 | - | `play`, `pause`, `icon` |
| `<media-mute-button>` | 静音/取消静音 | - | `muted`, `unmuted`, `volume-high`, `volume-low`, `volume-off`, `icon` |
| `<media-fullscreen-button>` | 全屏切换 | - | `enter-fullscreen`, `exit-fullscreen`, `icon` |
| `<media-pip-button>` | 画中画 | - | `enter-pip`, `exit-pip`, `icon` |
| `<media-airplay-button>` | AirPlay 投屏 | - | `airplay`, `icon` |
| `<media-cast-button>` | Chromecast 投屏 | - | `cast`, `icon` |
| `<media-captions-button>` | 字幕开关 | - | `on`, `off`, `icon` |
| `<media-live-button>` | 直播指示器 | - | `live`, `icon` |
| `<media-loop-button>` | 循环播放 | - | `on`, `off`, `icon` |
| `<media-playback-rate-button>` | 播放速率 | - | - |
| `<media-seek-forward-button>` | 快进 | `seekoffset` | `seek-forward`, `icon` |
| `<media-seek-backward-button>` | 快退 | `seekoffset` | `seek-backward`, `icon` |
| `<media-settings-menu-button>` | 设置菜单按钮 | - | `icon` |

## 显示类组件

| 组件 | 说明 | 关键属性 |
|------|------|----------|
| `<media-time-display>` | 当前时间 | `showduration`（同时显示总时长） |
| `<media-duration-display>` | 总时长 | - |
| `<media-poster-image>` | 封面图片 | `src`, `crossorigin`, `placeholder`, `slot="poster"` |
| `<media-loading-indicator>` | 加载指示器 | - |
| `<media-preview-thumbnail>` | 预览缩略图 | `src`, `time`, `maxCanvasWidth`, `maxCanvasHeight`, 配合 `<media-time-range>` 使用 |
| `<media-text-display>` | 文本显示 | 用于主题中显示标题等 |

## 滑块类组件

| 组件 | 说明 | 关键属性 |
|------|------|----------|
| `<media-time-range>` | 时间轴进度条 | `step`, `no-preview` | 
| `<media-volume-range>` | 音量滑块 | `step`, `min`, `max` |

### media-time-range Slots

| Slot | 说明 |
|------|------|
| `preview` | 预览内容区域（缩略图、时间等） |
| `preview-chapter` | 章节预览文本 |
| `preview-time` | 预览时间文本 |
| `preview-thumbnail` | 预览缩略图 |

### media-time-range Parts

| Part | 说明 |
|------|------|
| `preview-box` | 预览浮层容器 |
| `progress` | 已播放进度条 |
| `buffered` | 缓冲进度条 |
| `track` | 轨道背景 |
| `thumb` | 滑块手柄 |

## 菜单类组件

| 组件 | 说明 | 关键属性 |
|------|------|----------|
| `<media-settings-menu>` | 设置菜单容器 | `anchor`（定位方式：`auto`, `top right` 等） |
| `<media-settings-menu-item>` | 设置菜单项 | - |
| `<media-captions-menu>` | 字幕选择菜单 | - |
| `<media-rendition-menu>` | 画质选择菜单 | - |
| `<media-audio-track-menu>` | 音轨选择菜单 | - |
| `<media-playback-rate-menu>` | 播放速率菜单 | - |
| `<media-context-menu>` | 右键上下文菜单 | - |

### 菜单使用模式

```html
<!-- 基础设置菜单 -->
<media-settings-menu-button>
  <media-settings-menu hidden anchor="auto">
    <media-settings-menu-item>
      Speed
      <media-playback-rate-menu slot="submenu" hidden></media-playback-rate-menu>
    </media-settings-menu-item>
    <media-settings-menu-item>
      Quality
      <media-rendition-menu slot="submenu" hidden></media-rendition-menu>
    </media-settings-menu-item>
    <media-settings-menu-item>
      Captions
      <media-captions-menu slot="submenu" hidden></media-captions-menu>
    </media-settings-menu-item>
    <media-settings-menu-item>
      Audio
      <media-audio-track-menu slot="submenu" hidden></media-audio-track-menu>
    </media-settings-menu-item>
  </media-settings-menu>
</media-settings-menu-button>
```

---

## React 包装组件命名

所有 React 包装组件使用 PascalCase 命名：

| Web Component | React Component |
|---------------|-----------------|
| `<media-controller>` | `<MediaController>` |
| `<media-control-bar>` | `<MediaControlBar>` |
| `<media-play-button>` | `<MediaPlayButton>` |
| `<media-mute-button>` | `<MediaMuteButton>` |
| `<media-fullscreen-button>` | `<MediaFullscreenButton>` |
| `<media-pip-button>` | `<MediaPipButton>` |
| `<media-airplay-button>` | `<MediaAirplayButton>` |
| `<media-cast-button>` | `<MediaCastButton>` |
| `<media-captions-button>` | `<MediaCaptionsButton>` |
| `<media-live-button>` | `<MediaLiveButton>` |
| `<media-loop-button>` | `<MediaLoopButton>` |
| `<media-playback-rate-button>` | `<MediaPlaybackRateButton>` |
| `<media-playback-rate-menu>` | `<MediaPlaybackRateMenu>` |
| `<media-seek-forward-button>` | `<MediaSeekForwardButton>` |
| `<media-seek-backward-button>` | `<MediaSeekBackwardButton>` |
| `<media-settings-menu-button>` | `<MediaSettingsMenuButton>` |
| `<media-settings-menu>` | `<MediaSettingsMenu>` |
| `<media-settings-menu-item>` | `<MediaSettingsMenuItem>` |
| `<media-time-display>` | `<MediaTimeDisplay>` |
| `<media-duration-display>` | `<MediaDurationDisplay>` |
| `<media-time-range>` | `<MediaTimeRange>` |
| `<media-volume-range>` | `<MediaVolumeRange>` |
| `<media-poster-image>` | `<MediaPosterImage>` |
| `<media-loading-indicator>` | `<MediaLoadingIndicator>` |
| `<media-preview-thumbnail>` | `<MediaPreviewThumbnail>` |
| `<media-captions-menu>` | `<MediaCaptionsMenu>` |
| `<media-rendition-menu>` | `<MediaRenditionMenu>` |
| `<media-audio-track-menu>` | `<MediaAudioTrackMenu>` |
| `<media-text-display>` | `<MediaTextDisplay>` |
| `<media-context-menu>` | `<MediaContextMenu>` |

---

## media-controller Slots 布局

| Slot | 位置 | 说明 |
|------|------|------|
| `media` | 底层 | 媒体元素（必需） |
| `poster` | 媒体上方 | 封面图片 |
| (default) | 底部 (bottom-chrome) | 默认控件区域 |
| `top-chrome` | 顶部 | 顶部控件 |
| `middle-chrome` | 中间 | 中间层（字幕等） |
| `centered-chrome` | 居中 | 居中控件（大播放按钮等） |
| `bottom-chrome` | 底部 | 底部控件 |

---

## 安装

```bash
npm install media-chrome
```

```html
<!-- CDN -->
<script type="module" src="https://cdn.jsdelivr.net/npm/media-chrome@4/+esm"></script>
```

主题组件需要额外引入：

```js
import "media-chrome";
import "media-chrome/media-theme-element";
```
