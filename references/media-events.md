# Media Chrome 事件系统

## 事件类型

Media Chrome 使用两种类型的事件：

1. **请求事件（Request Events）** - 用户操作触发的请求
2. **状态变更事件（State Change Events）** - 媒体状态变化触发的事件

---

## 请求事件（Request Events）

用户操作（如点击按钮）触发的请求事件，以 `request` 结尾。

### 播放控制

#### mediaplayrequest
**触发时机：** 用户点击播放按钮

```javascript
controller.addEventListener('mediaplayrequest', (e) => {
  console.log('Play requested');
});
```

#### mediapauserequest
**触发时机：** 用户点击暂停按钮

```javascript
controller.addEventListener('mediapauserequest', (e) => {
  console.log('Pause requested');
});
```

### 音量控制

#### mediamuterequest
**触发时机：** 用户点击静音按钮

```javascript
controller.addEventListener('mediamuterequest', (e) => {
  console.log('Mute requested');
});
```

#### mediaunmuterequest
**触发时机：** 用户取消静音

```javascript
controller.addEventListener('mediaunmuterequest', (e) => {
  console.log('Unmute requested');
});
```

#### mediavolumerequest
**触发时机：** 用户调整音量滑块

```javascript
controller.addEventListener('mediavolumerequest', (e) => {
  console.log('Volume requested:', e.detail);
});
```

**e.detail：**
```javascript
{
  volume: 0.8 // 音量值 0-1
}
```

### 时间控制

#### mediaseekrequest
**触发时机：** 用户拖动时间轴

```javascript
controller.addEventListener('mediaseekrequest', (e) => {
  console.log('Seek requested:', e.detail);
});
```

**e.detail：**
```javascript
{
  time: 45.5 // 跳转到的秒数
}
```

### 全屏控制

#### mediafullscreenrequest
**触发时机：** 用户点击全屏按钮

```javascript
controller.addEventListener('mediafullscreenrequest', (e) => {
  console.log('Fullscreen requested');
});
```

#### mediaexitfullscreenrequest
**触发时机：** 用户退出全屏

```javascript
controller.addEventListener('mediaexitfullscreenrequest', (e) => {
  console.log('Exit fullscreen requested');
});
```

### 画中画控制

#### mediapiprequest
**触发时机：** 用户开启画中画

```javascript
controller.addEventListener('mediapiprequest', (e) => {
  console.log('PiP requested');
});
```

#### mediaexitpiprequest
**触发时机：** 用户退出画中画

```javascript
controller.addEventListener('mediaexitpiprequest', (e) => {
  console.log('Exit PiP requested');
});
```

### 播放速率

#### mediaplaybackraterequest
**触发时机：** 用户更改播放速率

```javascript
controller.addEventListener('mediaplaybackraterequest', (e) => {
  console.log('Playback rate requested:', e.detail);
});
```

**e.detail：**
```javascript
{
  playbackRate: 1.5 // 播放速率
}
```

---

## 状态变更事件（State Change Events）

媒体状态变化触发的事件，反映实际的状态改变。

### 播放状态

#### mediapausedchange
**触发时机：** 播放/暂停状态变化

```javascript
controller.addEventListener('mediapausedchange', (e) => {
  console.log('Paused:', e.detail);
});
```

**e.detail：**
```javascript
{
  paused: true // 是否暂停
}
```

### 音量状态

#### mediavolumechange
**触发时机：** 音量值变化

```javascript
controller.addEventListener('mediavolumechange', (e) => {
  console.log('Volume:', e.detail);
});
```

**e.detail：**
```javascript
{
  volume: 0.7,
  muted: false
}
```

#### mediamutedchange
**触发时机：** 静音状态变化

```javascript
controller.addEventListener('mediamutedchange', (e) => {
  console.log('Muted:', e.detail);
});
```

**e.detail：**
```javascript
{
  muted: true // 是否静音
}
```

### 时间状态

#### mediatimeupdate
**触发时机：** 播放时间更新（高频触发）

```javascript
controller.addEventListener('mediatimeupdate', (e) => {
  console.log('Time:', e.detail);
});
```

**e.detail：**
```javascript
{
  time: 23.5, // 当前时间（秒）
  duration: 120 // 总时长
}
```

#### mediadurationchange
**触发时机：** 媒体时长变化（通常在元数据加载后）

```javascript
controller.addEventListener('mediadurationchange', (e) => {
  console.log('Duration:', e.detail);
});
```

**e.detail：**
```javascript
{
  duration: 120 // 总时长（秒）
}
```

### 全屏状态

#### mediafullscreenchange
**触发时机：** 全屏状态变化

```javascript
controller.addEventListener('mediafullscreenchange', (e) => {
  console.log('Fullscreen:', e.detail);
});
```

**e.detail：**
```javascript
{
  fullscreen: true // 是否全屏
}
```

### 加载状态

#### medialoadingchange
**触发时机：** 加载状态变化

```javascript
controller.addEventListener('medialoadingchange', (e) => {
  console.log('Loading:', e.detail);
});
```

**e.detail：**
```javascript
{
  loading: true // 是否正在加载
}
```

---

## 完整事件列表

### 请求事件

| 事件名 | 触发时机 | e.detail |
|--------|---------|----------|
| `mediaplayrequest` | 请求播放 | - |
| `mediapauserequest` | 请求暂停 | - |
| `mediamuterequest` | 请求静音 | - |
| `mediaunmuterequest` | 请求取消静音 | - |
| `mediavolumerequest` | 请求音量变化 | `{ volume }` |
| `mediaseekrequest` | 请求跳转 | `{ time }` |
| `mediafullscreenrequest` | 请求全屏 | - |
| `mediaexitfullscreenrequest` | 请求退出全屏 | - |
| `mediapiprequest` | 请求画中画 | - |
| `mediaexitpiprequest` | 请求退出画中画 | - |
| `mediaplaybackraterequest` | 请求速率变化 | `{ playbackRate }` |
| `mediaaudiotrackrequest` | 请求音轨变化 | `{ audiotrack }` |
| `mediarenderrequest` | 请求渲染变化 | - |
| `mediasubtitlesrequest` | 请求字幕变化 | `{ subtitles }` |

### 状态变更事件

| 事件名 | 触发时机 | e.detail |
|--------|---------|----------|
| `mediapausedchange` | 暂停状态变化 | `{ paused }` |
| `mediavolumechange` | 音量变化 | `{ volume, muted }` |
| `mediamutedchange` | 静音状态变化 | `{ muted }` |
| `mediatimeupdate` | 播放时间更新 | `{ time, duration }` |
| `mediadurationchange` | 时长变化 | `{ duration }` |
| `mediafullscreenchange` | 全屏状态变化 | `{ fullscreen }` |
| `medialoadingchange` | 加载状态变化 | `{ loading }` |
| `mediaplaybackratechange` | 播放速率变化 | `{ playbackRate }` |

---

## 使用示例

### 监听播放状态

```javascript
const controller = document.querySelector('media-controller');

// 监听播放请求
controller.addEventListener('mediaplayrequest', () => {
  console.log('User wants to play');
  // 可以在这里添加自定义逻辑，如记录分析数据
});

// 监听状态变化
controller.addEventListener('mediapausedchange', (e) => {
  if (e.detail.paused) {
    console.log('Video paused');
  } else {
    console.log('Video playing');
  }
});
```

### 监听时间更新

```javascript
// 注意：此事件高频触发，避免在回调中执行复杂操作
controller.addEventListener('mediatimeupdate', (e) => {
  const { time, duration } = e.detail;
  const progress = (time / duration) * 100;
  
  // 更新进度条或其他 UI
  console.log(`Progress: ${progress.toFixed(1)}%`);
});
```

### 监听音量变化

```javascript
controller.addEventListener('mediavolumechange', (e) => {
  const { volume, muted } = e.detail;
  
  // 保存用户音量偏好
  localStorage.setItem('volume', volume);
  localStorage.setItem('muted', muted);
});

// 恢复音量偏好
const savedVolume = localStorage.getItem('volume');
if (savedVolume) {
  controller.dispatchEvent(new CustomEvent('mediavolumerequest', {
    detail: { volume: parseFloat(savedVolume) }
  }));
}
```

### 自定义事件处理

```javascript
// 阻止默认行为，添加自定义逻辑
controller.addEventListener('mediaseekrequest', (e) => {
  e.preventDefault();
  
  const time = e.detail.time;
  
  // 自定义跳转逻辑，如添加限制
  if (time > 60) {
    console.log('Seeking beyond 1 minute not allowed');
    return;
  }
  
  // 手动执行跳转
  const video = controller.querySelector('video');
  video.currentTime = time;
});
```

### 监听所有事件

```javascript
const allEvents = [
  'mediaplayrequest', 'mediapauserequest',
  'mediamuterequest', 'mediaunmuterequest',
  'mediavolumerequest', 'mediaseekrequest',
  'mediapausedchange', 'mediavolumechange',
  'mediatimeupdate', 'mediadurationchange'
];

allEvents.forEach(event => {
  controller.addEventListener(event, (e) => {
    console.log(`[${event}]`, e.detail || 'no detail');
  });
});
```

---

## 事件与属性对应关系

| 事件 | 对应属性 |
|------|----------|
| `mediapausedchange` | `mediapaused` |
| `mediavolumechange` | `mediavolume` |
| `mediamutedchange` | `mediamuted` |
| `mediatimeupdate` | `mediatime` |
| `mediadurationchange` | `mediaduration` |
| `mediafullscreenchange` | `mediaisfullscreen` |
| `medialoadingchange` | `medialoading` |
| `mediaplaybackratechange` | `mediaplaybackrate` |

**读取属性：**
```javascript
const controller = document.querySelector('media-controller');

// 读取当前状态
console.log('Paused:', controller.medapaused);
console.log('Volume:', controller.mediavolume);
console.log('Time:', controller.mediatime);
```

---

## 性能注意事项

### 1. 避免在高频事件中执行复杂操作

```javascript
// ❌ 错误：在每次时间更新时执行复杂操作
controller.addEventListener('mediatimeupdate', (e) => {
  // 避免这样做
  expensiveOperation();
});

// ✅ 正确：节流处理
let lastUpdate = 0;
controller.addEventListener('mediatimeupdate', (e) => {
  const now = Date.now();
  if (now - lastUpdate > 1000) { // 每秒最多一次
    expensiveOperation();
    lastUpdate = now;
  }
});
```

### 2. 及时移除事件监听器

```javascript
const handler = (e) => console.log(e);

// 添加监听
controller.addEventListener('mediatimeupdate', handler);

// 及时移除
controller.removeEventListener('mediatimeupdate', handler);
```

### 3. 使用 requestAnimationFrame

```javascript
let ticking = false;

controller.addEventListener('mediatimeupdate', (e) => {
  if (!ticking) {
    requestAnimationFrame(() => {
      updateUI(e.detail);
      ticking = false;
    });
    ticking = true;
  }
});
```
