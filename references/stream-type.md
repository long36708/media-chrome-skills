# 流类型（Stream Type）

## 概述

Media Chrome 的 `media-controller` 提供了 `mediastreamtype` 状态，用于区分当前媒体是直播流还是点播内容。

## 可用值

| 值 | 说明 |
|------|------|
| `on-demand` | 点播/VOD 内容，时长已知 |
| `live` | 直播流，时长未知或永不结束 |
| （空） | 未知，媒体尚未加载足够信息判断 |

## 核心差异

**点播（on-demand）：**
- 时长已知
- 进度条（media-time-range）可正常显示和使用
- 支持章节标记
- 支持多音轨切换

**直播（live）：**
- 时长未知（通常为 `Infinity`）
- 进度条可能需要隐藏或仅显示 DVR 窗口
- 通常配合 `media-live-button` 使用
- 可能支持 DVR 回看

## 基于 streamtype 的 UI 适配

### 隐藏直播流的进度条

```css
media-controller[mediastreamtype=live] media-time-range {
  display: none;
}
```

### 直播流显示 live 指示器

```html
<media-controller>
  <video slot="media" src="live-stream.m3u8"></video>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-live-button></media-live-button>
    <media-time-range></media-time-range>
    <media-mute-button></media-mute-button>
    <media-fullscreen-button></media-fullscreen-button>
  </media-control-bar>
</media-controller>
```

### 混合布局（同时支持 live 和 on-demand）

```css
/* 点播时显示完整控件 */
media-controller[mediastreamtype="on-demand"] .full-controls {
  display: flex;
}

/* 直播时隐藏进度条 */
media-controller[mediastreamtype=live] media-time-range {
  display: none;
}

/* DVR 直播时显示时间范围（有回看窗口） */
media-controller[mediastreamtype=live] .dvr-controls {
  display: flex;
}
```

## 设置默认流类型

通过 `defaultstreamtype` 属性在媒体加载前就告知控制器流类型，避免初始布局闪烁：

```html
<!-- 直播流 -->
<media-controller defaultstreamtype="live">
  <hls-video slot="media" src="live.m3u8" stream-type="live"></hls-video>
  <!-- 控件 -->
</media-controller>

<!-- 点播 -->
<media-controller defaultstreamtype="on-demand">
  <video slot="media" src="video.mp4"></video>
  <!-- 控件 -->
</media-controller>
```

## stream-type 属性（媒体元素）

许多自定义媒体元素支持 `stream-type` 属性，用于告知元素本身如何处理媒体：

```html
<hls-video slot="media" src="playlist.m3u8" stream-type="on-demand" crossorigin>
</hls-video>
```

| 值 | 说明 |
|------|------|
| `on-demand` | 点播，有确定时长 |
| `live` | 直播，无确定时长 |
| `dvr` | DVR 直播，有回看窗口 |

## DVR 相关状态

| 状态 | 说明 |
|------|------|
| `mediastreamtype` | `"live"` 或 `"on-demand"` |
| `mediatargetlivewindow` | 直播回看窗口（秒），`0` 表示普通直播，`>0` 表示 DVR |
| `mediatimeislive` | 是否正在播放直播位置（而非回看位置） |

### DVR 跳转到直播位置

```javascript
controller.addEventListener('mediaseektoliverequest', (e) => {
  console.log('Seek to live requested');
});
```

## MediaStore 中的 StreamType

```tsx
import { useMediaSelector, StreamTypes } from 'media-chrome/react/media-store';

const streamType = useMediaSelector(state => state.mediaStreamType);
// streamType: StreamTypes.LIVE | StreamTypes.ON_DEMAND | StreamTypes.UNKNOWN
```

> 注意：`mediaStreamType` 对原生 `<video>` 元素通过 `duration === Infinity` 推断，对自定义元素（如 `<mux-video>`）完全支持。
