# MediaStore 使用详解

## 什么是 MediaStore

MediaStore 是 Media Chrome 的状态管理系统，提供响应式的媒体状态管理。主要用于 React 等现代框架中，通过 hooks 访问和控制媒体状态。

---

## React 集成

### 安装

```bash
npm install media-chrome
```

### 基础使用

```jsx
import { 
  MediaController, 
  MediaPlayButton,
  MediaMuteButton,
  useMediaState 
} from 'media-chrome/react';

function VideoPlayer() {
  return (
    <MediaController>
      <video slot="media" src="video.mp4" />
      <MediaPlayButton />
      <MediaMuteButton />
    </MediaController>
  );
}
```

---

## useMediaState Hook

### 用法

```jsx
import { useMediaState } from 'media-chrome/react';

function CustomPlayButton() {
  const paused = useMediaState('paused');
  
  return (
    <button>
      {paused ? 'Play' : 'Pause'}
    </button>
  );
}
```

### 支持的状态

| 状态名 | 返回类型 | 说明 |
|--------|---------|------|
| `paused` | boolean | 是否暂停 |
| `muted` | boolean | 是否静音 |
| `volume` | number | 音量值（0-1） |
| `time` | number | 当前时间（秒） |
| `duration` | number | 总时长（秒） |
| `buffered` | TimeRanges | 缓冲范围 |
| `playbackRate` | number | 播放速率 |
| `fullscreen` | boolean | 是否全屏 |
| `pip` | boolean | 是否画中画 |
| `loading` | boolean | 是否加载中 |
| `ended` | boolean | 是否播放结束 |
| `error` | MediaError | 错误信息 |

### 完整示例

```jsx
import { useMediaState } from 'media-chrome/react';

function MediaPlayerInfo() {
  const paused = useMediaState('paused');
  const time = useMediaState('time');
  const duration = useMediaState('duration');
  const volume = useMediaState('volume');
  const muted = useMediaState('muted');
  const loading = useMediaState('loading');
  
  const progress = duration > 0 ? (time / duration) * 100 : 0;
  
  return (
    <div className="player-info">
      <p>Status: {paused ? 'Paused' : 'Playing'}</p>
      <p>Time: {formatTime(time)} / {formatTime(duration)}</p>
      <p>Progress: {progress.toFixed(1)}%</p>
      <p>Volume: {muted ? 'Muted' : `${(volume * 100).toFixed(0)}%`}</p>
      {loading && <p>Loading...</p>}
    </div>
  );
}

function formatTime(seconds) {
  const mins = Math.floor(seconds / 60);
  const secs = Math.floor(seconds % 60);
  return `${mins}:${secs.toString().padStart(2, '0')}`;
}
```

---

## useMediaDispatch Hook

### 用法

```jsx
import { useMediaDispatch } from 'media-chrome/react';

function CustomControls() {
  const dispatch = useMediaDispatch();
  
  const handlePlay = () => {
    dispatch({ type: 'play' });
  };
  
  const handlePause = () => {
    dispatch({ type: 'pause' });
  };
  
  const handleSeek = (time) => {
    dispatch({ type: 'seek', detail: { time } });
  };
  
  const handleVolume = (volume) => {
    dispatch({ type: 'volume', detail: { volume } });
  };
  
  return (
    <div>
      <button onClick={handlePlay}>Play</button>
      <button onClick={handlePause}>Pause</button>
      <button onClick={() => handleSeek(30)}>Seek to 30s</button>
      <button onClick={() => handleVolume(0.5)}>Volume 50%</button>
    </div>
  );
}
```

### 支持的动作类型

| 动作类型 | detail | 说明 |
|---------|--------|------|
| `play` | - | 播放 |
| `pause` | - | 暂停 |
| `mute` | - | 静音 |
| `unmute` | - | 取消静音 |
| `volume` | `{ volume }` | 设置音量（0-1） |
| `seek` | `{ time }` | 跳转到指定时间（秒） |
| `playbackrate` | `{ playbackRate }` | 设置播放速率 |
| `fullscreen` | - | 进入全屏 |
| `exitfullscreen` | - | 退出全屏 |
| `pip` | - | 进入画中画 |
| `exitpip` | - | 退出画中画 |

---

## useMediaSelector Hook

### 用法

使用选择器函数自定义状态派生。

```jsx
import { useMediaSelector } from 'media-chrome/react';

function ProgressBar() {
  const progress = useMediaSelector((state) => {
    const { time, duration } = state;
    return duration > 0 ? (time / duration) * 100 : 0;
  });
  
  return (
    <div className="progress-bar">
      <div style={{ width: `${progress}%` }} />
    </div>
  );
}
```

### 状态对象

```javascript
{
  paused: boolean,
  muted: boolean,
  volume: number,
  time: number,
  duration: number,
  buffered: TimeRanges,
  playbackRate: number,
  fullscreen: boolean,
  pip: boolean,
  loading: boolean,
  ended: boolean,
  error: MediaError | null
}
```

---

## 完整播放器示例

```jsx
import {
  MediaController,
  useMediaState,
  useMediaDispatch
} from 'media-chrome/react';

function CustomVideoPlayer({ src }) {
  return (
    <MediaController>
      <video slot="media" src={src} />
      <PlayerUI />
    </MediaController>
  );
}

function PlayerUI() {
  const paused = useMediaState('paused');
  const time = useMediaState('time');
  const duration = useMediaState('duration');
  const volume = useMediaState('volume');
  const muted = useMediaState('muted');
  const loading = useMediaState('loading');
  
  const dispatch = useMediaDispatch();
  
  const handlePlayPause = () => {
    dispatch({ type: paused ? 'play' : 'pause' });
  };
  
  const handleSeek = (e) => {
    const time = parseFloat(e.target.value);
    dispatch({ type: 'seek', detail: { time } });
  };
  
  const handleVolume = (e) => {
    const volume = parseFloat(e.target.value);
    dispatch({ type: 'volume', detail: { volume } });
  };
  
  const handleMute = () => {
    dispatch({ type: muted ? 'unmute' : 'mute' });
  };
  
  return (
    <div className="player-controls">
      {loading && <div className="loading">Loading...</div>}
      
      <button onClick={handlePlayPause}>
        {paused ? '▶ Play' : '⏸ Pause'}
      </button>
      
      <div className="time">
        {formatTime(time)} / {formatTime(duration)}
      </div>
      
      <input
        type="range"
        min="0"
        max={duration || 0}
        value={time}
        onChange={handleSeek}
        className="time-slider"
      />
      
      <button onClick={handleMute}>
        {muted ? '🔇' : volume > 0.5 ? '🔊' : '🔉'}
      </button>
      
      <input
        type="range"
        min="0"
        max="1"
        step="0.1"
        value={muted ? 0 : volume}
        onChange={handleVolume}
        className="volume-slider"
      />
    </div>
  );
}

function formatTime(seconds) {
  if (isNaN(seconds)) return '0:00';
  const mins = Math.floor(seconds / 60);
  const secs = Math.floor(seconds % 60);
  return `${mins}:${secs.toString().padStart(2, '0')}`;
}
```

---

## 高级用法

### 自定义 Hook

```jsx
import { useMediaState, useMediaDispatch } from 'media-chrome/react';

// 创建自定义 hook
function useMediaPlayer() {
  const paused = useMediaState('paused');
  const time = useMediaState('time');
  const duration = useMediaState('duration');
  const volume = useMediaState('volume');
  const muted = useMediaState('muted');
  const loading = useMediaState('loading');
  const ended = useMediaState('ended');
  
  const dispatch = useMediaDispatch();
  
  const play = () => dispatch({ type: 'play' });
  const pause = () => dispatch({ type: 'pause' });
  const seek = (time) => dispatch({ type: 'seek', detail: { time } });
  const setVolume = (volume) => dispatch({ type: 'volume', detail: { volume } });
  const mute = () => dispatch({ type: 'mute' });
  const unmute = () => dispatch({ type: 'unmute' });
  const toggle = () => dispatch({ type: paused ? 'play' : 'pause' });
  
  const progress = duration > 0 ? (time / duration) * 100 : 0;
  
  return {
    // 状态
    paused,
    time,
    duration,
    volume,
    muted,
    loading,
    ended,
    progress,
    
    // 动作
    play,
    pause,
    toggle,
    seek,
    setVolume,
    mute,
    unmute,
  };
}

// 使用自定义 hook
function MyPlayer() {
  const player = useMediaPlayer();
  
  return (
    <div>
      <button onClick={player.toggle}>
        {player.paused ? 'Play' : 'Pause'}
      </button>
      <div>Progress: {player.progress.toFixed(1)}%</div>
    </div>
  );
}
```

### 多个播放器协调

```jsx
import { createContext, useContext } from 'react';
import { useMediaState, useMediaDispatch } from 'media-chrome/react';

const PlayerContext = createContext();

function PlayerProvider({ children }) {
  const currentPlaying = useMediaState('paused');
  
  // 当一个播放器播放时，暂停其他播放器
  const handlePlay = () => {
    // 实现播放器协调逻辑
  };
  
  return (
    <PlayerContext.Provider value={{ handlePlay }}>
      {children}
    </PlayerContext.Provider>
  );
}
```

---

## TypeScript 支持

Media Chrome 提供完整的 TypeScript 类型定义。

```typescript
import { 
  MediaController, 
  useMediaState, 
  useMediaDispatch,
  MediaState,
  MediaAction 
} from 'media-chrome/react';

// 状态类型
interface PlayerState {
  paused: boolean;
  time: number;
  duration: number;
  volume: number;
  muted: boolean;
  loading: boolean;
}

// 使用类型
function TypedPlayer() {
  const paused: boolean = useMediaState('paused');
  const time: number = useMediaState('time');
  const dispatch = useMediaDispatch();
  
  const handlePlay = () => {
    dispatch({ type: 'play' } as MediaAction);
  };
  
  return <button onClick={handlePlay}>Play</button>;
}
```

---

## 性能优化

### 1. 避免不必要的重新渲染

```jsx
import { useMemo } from 'react';
import { useMediaSelector } from 'media-chrome/react';

// ❌ 错误：监听所有状态变化
function PlayerInfo() {
  const paused = useMediaState('paused');
  const time = useMediaState('time'); // 高频变化
  const duration = useMediaState('duration');
  
  return <div>{paused ? 'Paused' : 'Playing'}</div>;
}

// ✅ 正确：只监听需要的状态
function PlayerInfo() {
  const paused = useMediaState('paused');
  return <div>{paused ? 'Paused' : 'Playing'}</div>;
}
```

### 2. 使用选择器优化

```jsx
// ✅ 使用选择器只派生需要的状态
const progress = useMediaSelector((state) => {
  const { time, duration } = state;
  return duration > 0 ? (time / duration) * 100 : 0;
});
```

### 3. 拆分组件

```jsx
// ✅ 将高频更新的状态隔离到单独组件
function TimeDisplay() {
  const time = useMediaState('time');
  return <span>{formatTime(time)}</span>;
}

function PlayButton() {
  const paused = useMediaState('paused');
  const dispatch = useMediaDispatch();
  
  return (
    <button onClick={() => dispatch({ type: paused ? 'play' : 'pause' })}>
      {paused ? 'Play' : 'Pause'}
    </button>
  );
}

// 父组件不会因为时间更新而重新渲染
function PlayerControls() {
  return (
    <div>
      <PlayButton />
      <TimeDisplay />
    </div>
  );
}
```

---

## 注意事项

1. **必须在 MediaController 内使用**：hooks 只能在 `MediaController` 组件的子组件中使用
2. **状态更新是异步的**：状态更新后不会立即反映，需要等待下一次渲染
3. **避免在 hooks 中执行副作用**：使用 `useEffect` 处理副作用

```jsx
import { useEffect } from 'react';
import { useMediaState } from 'media-chrome/react';

function PlayerAnalytics() {
  const paused = useMediaState('paused');
  
  // ✅ 正确：在 useEffect 中处理副作用
  useEffect(() => {
    if (!paused) {
      // 发送播放事件到分析系统
      analytics.track('play');
    }
  }, [paused]);
  
  return null;
}
```
