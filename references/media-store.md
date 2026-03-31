# MediaStore 使用详解

## 概述

MediaStore 是 Media Chrome 的底层状态管理系统，管理所有媒体状态和状态变更请求。React 项目可通过 `media-chrome/react/media-store` 导入 Context Provider 和 Hooks 直接集成。

**两种 React 集成方式：**
1. **组件包装器** (`media-chrome/react`)：使用预包装的 React 组件，如 `<MediaController>`、`<MediaPlayButton>`
2. **MediaStore Hooks** (`media-chrome/react/media-store`)：完全自定义 UI，使用 `<MediaProvider>` + Hooks

---

## 方式一：React 包装组件

```jsx
import {
  MediaController,
  MediaControlBar,
  MediaPlayButton,
  MediaSeekBackwardButton,
  MediaSeekForwardButton,
  MediaMuteButton,
  MediaVolumeRange,
  MediaTimeRange,
  MediaTimeDisplay,
} from 'media-chrome/react';

const SimplePlayer = () => {
  return (
    <MediaController>
      <video
        slot="media"
        src="video.mp4"
        preload="auto"
        muted
        crossOrigin=""
      />
      <MediaControlBar>
        <MediaPlayButton />
        <MediaSeekBackwardButton />
        <MediaSeekForwardButton />
        <MediaTimeRange />
        <MediaTimeDisplay showDuration />
        <MediaMuteButton />
        <MediaVolumeRange />
      </MediaControlBar>
    </MediaController>
  );
};
```

**命名规则：**
- 组件名使用 PascalCase：`<media-play-button>` → `<MediaPlayButton>`
- 属性名使用 camelCase：`seekoffset` → `seekOffset`，`showduration` → `showDuration`

---

## 方式二：MediaStore Hooks（完全自定义 UI）

### 导入

```tsx
import {
  MediaProvider,
  useMediaDispatch,
  useMediaSelector,
  useMediaRef,
  useMediaFullscreenRef,
  MediaActionTypes,
} from 'media-chrome/react/media-store';
```

### `<MediaProvider>`

Context Provider，包裹所有需要访问媒体状态的组件。

```tsx
<MediaProvider>
  {/* 子组件可以：读取状态、发送请求、作为媒体源 */}
</MediaProvider>
```

> 注意：与 Redux 的 Provider 不同，`<MediaProvider>` 应放在播放器组件内部或附近，而非全局。

### `useMediaRef()`

将媒体元素"连线"到 MediaStore，使其状态可被 `useMediaSelector()` 读取。

```tsx
const Video = () => {
  const mediaRef = useMediaRef();
  return (
    <video
      ref={mediaRef}
      style={{ width: '100vw' }}
      src="video.mp4"
      preload="auto"
      muted
      crossOrigin=""
    />
  );
};

// 也支持自定义媒体元素
import '@mux/mux-video';

const MuxVideo = () => {
  const mediaRef = useMediaRef();
  return (
    <mux-video
      ref={mediaRef}
      playback-id="DS00Spx1CV902MCtPj5WknGlR102V5HFkDe"
      metadata-video-title="Video Title"
    />
  );
};
```

### `useMediaFullscreenRef()`

全屏根元素引用。确保自定义控件在全屏时仍然可见。

```tsx
const PlayerContainer = ({ children }) => {
  const mediaFullscreenRef = useMediaFullscreenRef();
  return <div ref={mediaFullscreenRef}>{children}</div>;
};

// 使用
<MediaProvider>
  <PlayerContainer>
    <Video />
    <CustomControls />
  </PlayerContainer>
</MediaProvider>
```

### `useMediaSelector()`

读取 MediaStore 中的状态。传入选择器函数获取所需状态。

```tsx
const PlayButton = () => {
  const mediaPaused = useMediaSelector(state => state.mediaPaused);
  const mediaVolume = useMediaSelector(state => state.mediaVolume);

  return <button>{mediaPaused ? 'Play' : 'Pause'} (vol: {mediaVolume})</button>;
};
```

### MediaState 属性完整列表

| Name | Type | Description |
|------|------|-------------|
| `mediaPaused` | `boolean` | 是否暂停 |
| `mediaHasPlayed` | `boolean` | 是否曾经播放过 |
| `mediaLoading` | `boolean` | 是否正在加载 |
| `mediaEnded` | `boolean` | 是否播放结束 |
| `mediaPlaybackRate` | `number` | 播放速率（0-3） |
| `mediaCurrentTime` | `number` | 当前播放时间（秒） |
| `mediaDuration` | `number` | 总时长（秒），直播流为 `Infinity` |
| `mediaSeekable` | `[number, number]` | 可跳转的最早/最晚时间 |
| `mediaBuffered` | `[number, number][]` | 已缓冲的时间范围 |
| `mediaMuted` | `boolean` | 是否静音 |
| `mediaVolume` | `number` | 音量（0-1） |
| `mediaVolumeLevel` | `string` | 音量级别：`"high"`, `"medium"`, `"low"`, `"off"` |
| `mediaIsFullscreen` | `boolean` | 是否全屏 |
| `mediaIsPip` | `boolean` | 是否画中画 |
| `mediaSubtitlesList` | `TextTrackLike[]` | 可用字幕列表 |
| `mediaSubtitlesShowing` | `TextTrackLike[]` | 当前显示的字幕 |
| `mediaChaptersCues` | `CueLike[]` | 章节列表 |
| `mediaPreviewTime` | `number` | 预览时间（悬停时间轴时） |
| `mediaPreviewImage` | `string` | 预览缩略图 URL |
| `mediaPreviewCoords` | `[number, number, number, number]` | 缩略图坐标 `[x, y, width, height]` |
| `mediaPreviewChapter` | `string` | 预览章节文本 |
| `mediaStreamType` | `string` | 流类型：`"live"`, `"on-demand"`, `"unknown"` |
| `mediaTargetLiveWindow` | `number` | 直播回看窗口（秒），`Infinity` 表示无限回看 |
| `mediaTimeIsLive` | `boolean` | 是否正在播放直播位置 |
| `mediaRenditionList` | `Rendition[]` | 可用画质列表（需自定义媒体元素） |
| `mediaRenditionSelected` | `string \| undefined` | 当前选中的画质 ID |
| `mediaAudioTrackList` | `AudioTrack[]` | 可用音轨列表（需自定义媒体元素） |
| `mediaAudioTrackEnabled` | `string` | 当前启用的音轨 ID |
| `mediaIsCasting` | `boolean` | 是否正在 Chromecast 投屏 |
| `mediaIsAirplaying` | `boolean` | 是否正在 AirPlay 投屏 |
| `mediaVolumeUnavailable` | `string \| undefined` | 音量不可用原因 |
| `mediaFullscreenUnavailable` | `string \| undefined` | 全屏不可用原因 |
| `mediaPipUnavailable` | `string \| undefined` | 画中画不可用原因 |
| `mediaRenditionUnavailable` | `string \| undefined` | 画质切换不可用原因 |
| `mediaAudioTrackUnavailable` | `string \| undefined` | 音轨切换不可用原因 |
| `mediaCastUnavailable` | `string \| undefined` | Chromecast 不可用原因 |
| `mediaAirplayUnavailable` | `string \| undefined` | AirPlay 不可用原因 |

### Availability States

不可用状态为 `undefined` 时表示功能可用。

| Key | Value | Description |
|-----|-------|-------------|
| `UNAVAILABLE` | `"unavailable"` | 当前不可用，但可能稍后可用 |
| `UNSUPPORTED` | `"unsupported"` | 当前环境下永远不可用 |

```tsx
const airplayAvailable = useMediaSelector(state => !state.mediaAirplayUnavailable);
```

### VolumeLevels

`mediaVolumeLevel` 的可选值：

| Key | Value | Condition |
|-----|-------|-----------|
| `HIGH` | `"high"` | 未静音，音量 >= 75% |
| `MEDIUM` | `"medium"` | 未静音，50% <= 音量 < 75% |
| `LOW` | `"low"` | 未静音，0% < 音量 < 50% |
| `OFF` | `"off"` | 静音或音量为 0 |

### StreamTypes

| Key | Value | Description |
|-----|-------|-------------|
| `LIVE` | `"live"` | 直播流 |
| `ON_DEMAND` | `"on-demand"` | 点播内容 |
| `UNKNOWN` | `"unknown"` | 尚未加载足够信息判断 |

### Rendition 对象

```ts
type Rendition = {
  src?: string;
  id?: string;
  width?: number;
  height?: number;
  bitrate?: number;
  frameRate?: number;
  codec?: string;
  readonly selected: boolean;
};
```

### AudioTrack 对象

```ts
type AudioTrack = {
  id?: string;
  kind?: string;
  label: string;
  language: string;
  enabled: boolean;
};
```

### `useMediaDispatch()`

发送状态变更请求到 MediaStore。

```tsx
const dispatch = useMediaDispatch();

// 播放/暂停
const handleToggle = () => {
  dispatch({ type: MediaActionTypes.MEDIA_PLAY_REQUEST });
  // 或
  dispatch({ type: MediaActionTypes.MEDIA_PAUSE_REQUEST });
};

// 跳转
dispatch({ type: MediaActionTypes.MEDIA_SEEK_REQUEST, detail: 30 });

// 音量
dispatch({ type: MediaActionTypes.MEDIA_VOLUME_REQUEST, detail: 0.5 });

// 字幕
dispatch({ type: MediaActionTypes.MEDIA_TOGGLE_SUBTITLES_REQUEST });
```

### MediaActionTypes 完整列表

| Key | type | detail | Description |
|-----|------|--------|-------------|
| `MEDIA_PLAY_REQUEST` | `'mediaplayrequest'` | - | 请求播放 |
| `MEDIA_PAUSE_REQUEST` | `'mediapauserequest'` | - | 请求暂停 |
| `MEDIA_MUTE_REQUEST` | `'mediamuterequest'` | - | 请求静音 |
| `MEDIA_UNMUTE_REQUEST` | `'mediaunmuterequest'` | - | 请求取消静音 |
| `MEDIA_VOLUME_REQUEST` | `'mediavolumerequest'` | `number` (0-1) | 请求设置音量 |
| `MEDIA_SEEK_REQUEST` | `'mediaseekrequest'` | `number` | 请求跳转（秒） |
| `MEDIA_SEEK_TO_LIVE_REQUEST` | `'mediaseektoliverequest'` | - | 请求跳转到直播位置 |
| `MEDIA_PLAYBACK_RATE_REQUEST` | `'mediaplaybackraterequest'` | `number` | 请求设置播放速率 |
| `MEDIA_ENTER_FULLSCREEN_REQUEST` | `'mediaenterfullscreenrequest'` | - | 请求进入全屏 |
| `MEDIA_EXIT_FULLSCREEN_REQUEST` | `'mediaexitfullscreenrequest'` | - | 请求退出全屏 |
| `MEDIA_ENTER_PIP_REQUEST` | `'mediaenterpiprequest'` | - | 请求进入画中画 |
| `MEDIA_EXIT_PIP_REQUEST` | `'mediaexitpiprequest'` | - | 请求退出画中画 |
| `MEDIA_SHOW_SUBTITLES_REQUEST` | `'mediashowsubtitlesrequest'` | `TextTrackLike \| TextTrackLike[]` | 请求显示字幕 |
| `MEDIA_DISABLE_SUBTITLES_REQUEST` | `'mediadisablesubtitlesrequest'` | `TextTrackLike \| TextTrackLike[]` | 请求禁用字幕 |
| `MEDIA_TOGGLE_SUBTITLES_REQUEST` | `'mediatogglesubtitlesrequest'` | `boolean?` | 请求切换字幕 |
| `MEDIA_PREVIEW_REQUEST` | `'mediapreviewrequest'` | `number` | 请求预览指定时间 |
| `MEDIA_AIRPLAY_REQUEST` | `'mediaairplayrequest'` | - | 请求 AirPlay |
| `MEDIA_ENTER_CAST_REQUEST` | `'mediaentercastrequest'` | - | 请求开始 Chromecast |
| `MEDIA_EXIT_CAST_REQUEST` | `'mediaexitcastrequest'` | - | 请求结束 Chromecast |
| `MEDIA_RENDITION_REQUEST` | `'mediarenditionrequest'` | `string` (id) | 请求切换画质 |
| `MEDIA_AUDIO_TRACK_REQUEST` | `'mediaaudiotrackrequest'` | `string` (id) | 请求切换音轨 |

---

## 完整自定义播放器示例

```tsx
import {
  MediaProvider,
  useMediaDispatch,
  useMediaSelector,
  useMediaRef,
  useMediaFullscreenRef,
  MediaActionTypes,
} from 'media-chrome/react/media-store';

const Video = () => {
  const mediaRef = useMediaRef();
  return (
    <video
      ref={mediaRef}
      style={{ width: '100%' }}
      src="video.mp4"
      preload="auto"
      muted
      crossOrigin=""
    />
  );
};

const PlayerContainer = ({ children }) => {
  const mediaFullscreenRef = useMediaFullscreenRef();
  return <div ref={mediaFullscreenRef}>{children}</div>;
};

const PlayButton = () => {
  const dispatch = useMediaDispatch();
  const mediaPaused = useMediaSelector(state => state.mediaPaused);
  return (
    <button onClick={() => {
      const type = mediaPaused
        ? MediaActionTypes.MEDIA_PLAY_REQUEST
        : MediaActionTypes.MEDIA_PAUSE_REQUEST;
      dispatch({ type });
    }}>
      {mediaPaused ? 'Play' : 'Pause'}
    </button>
  );
};

const FullscreenButton = () => {
  const dispatch = useMediaDispatch();
  const mediaIsFullscreen = useMediaSelector(state => state.mediaIsFullscreen);
  return (
    <button onClick={() => {
      const type = mediaIsFullscreen
        ? MediaActionTypes.MEDIA_EXIT_FULLSCREEN_REQUEST
        : MediaActionTypes.MEDIA_ENTER_FULLSCREEN_REQUEST;
      dispatch({ type });
    }}>
      {mediaIsFullscreen ? 'Exit fullscreen' : 'Enter fullscreen'}
    </button>
  );
};

const VolumeControl = () => {
  const dispatch = useMediaDispatch();
  const mediaMuted = useMediaSelector(state => state.mediaMuted);
  const mediaVolume = useMediaSelector(state => state.mediaVolume);
  return (
    <div>
      <button onClick={() => {
        dispatch({
          type: mediaMuted
            ? MediaActionTypes.MEDIA_UNMUTE_REQUEST
            : MediaActionTypes.MEDIA_MUTE_REQUEST
        });
      }}>
        {mediaMuted ? 'Unmute' : 'Mute'}
      </button>
      <input
        type="range"
        min="0"
        max="1"
        step="0.05"
        value={mediaMuted ? 0 : mediaVolume}
        onChange={(e) => dispatch({
          type: MediaActionTypes.MEDIA_VOLUME_REQUEST,
          detail: parseFloat(e.target.value)
        })}
      />
    </div>
  );
};

const Player = () => {
  return (
    <MediaProvider>
      <PlayerContainer>
        <Video />
        <div style={{ display: 'flex', gap: '8px' }}>
          <PlayButton />
          <VolumeControl />
          <FullscreenButton />
        </div>
      </PlayerContainer>
    </MediaProvider>
  );
};

export default Player;
```

---

## 性能优化

### 只选择需要的状态

```tsx
// 好：只订阅 paused 状态
const paused = useMediaSelector(state => state.mediaPaused);

// 避免：在不需要高频更新状态时订阅
// const time = useMediaSelector(state => state.mediaCurrentTime);
```

### 分离高频更新组件

```tsx
// 将时间显示单独隔离，避免其他控件频繁重渲染
const TimeDisplay = () => {
  const time = useMediaSelector(state => state.mediaCurrentTime);
  const duration = useMediaSelector(state => state.mediaDuration);
  return <span>{formatTime(time)} / {formatTime(duration)}</span>;
};
```

---

## 注意事项

1. `<MediaProvider>` 应放在播放器组件内部，而非全局
2. `useMediaRef()` 必须用于需要连线到 MediaStore 的媒体元素
3. 画质列表、音轨列表等扩展状态需要自定义媒体元素（如 `<mux-video>`）才能支持
4. `mediaStreamType` 对 `<mux-video>` 完全支持，对原生 `<video>` 元素通过判断 `duration === Infinity` 来推断
5. `detail` 参数在 dispatch 中直接传递（不是 `{ value: ... }` 的形式）

---

## 参考链接

- NextJS 示例：https://media-chrome-demo-nextjs-mux.vercel.app/media-store-hooks
- Material UI 示例：https://media-chrome-demo-nextjs-mux.vercel.app/material-ui-player-chrome
- 源码：`examples/nextjs-with-typescript/`
