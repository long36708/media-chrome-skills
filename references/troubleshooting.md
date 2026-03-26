# Media Chrome 常见问题与踩坑指南

## 问题 1: 控件不显示或显示为未定义元素

### 症状
- 控件不显示
- 显示为普通 HTML 元素（如 `<media-play-button></media-play-button>` 显示为文本）
- 控件样式丢失

### 原因
- Web Components 未加载完成
- JavaScript 未正确引入
- 自定义元素未注册

### 解决方案

**方案 1: 隐藏未定义元素**
```css
/* 隐藏未定义的元素 */
:not(:defined) {
  visibility: hidden;
}

/* 定义后显示 */
media-controller:defined {
  visibility: visible;
}
```

**方案 2: 等待组件加载**
```javascript
// 等待所有组件定义完成
Promise.all([
  customElements.whenDefined('media-controller'),
  customElements.whenDefined('media-play-button'),
  customElements.whenDefined('media-mute-button')
]).then(() => {
  console.log('All components ready');
});
```

**方案 3: 正确引入脚本**
```html
<!-- 确保使用 type="module" -->
<script type="module" src="https://cdn.jsdelivr.net/npm/media-chrome@4/+esm"></script>

<!-- 或本地引入 -->
<script type="module">
  import 'media-chrome';
</script>
```

---

## 问题 2: 布局偏移/页面闪烁

### 症状
- 页面加载时播放器位置跳动
- 布局偏移影响用户体验
- Core Web Vitals 指标下降

### 原因
- 未设置固定宽高比
- 组件加载延迟导致布局重排

### 解决方案

**方案 1: 预设宽高比**
```css
media-controller:not([audio]) {
  display: block;
  max-width: 960px;
  aspect-ratio: 16 / 9;
  background: #000; /* 预设背景色 */
}
```

**方案 2: 使用容器预留空间**
```html
<div style="max-width: 960px; aspect-ratio: 16/9; background: #000;">
  <media-controller>
    <video slot="media" src="video.mp4"></video>
    <!-- 控件 -->
  </media-controller>
</div>
```

**方案 3: 修复 Safari 溢出**
```css
video {
  width: 100%;
  height: fit-content; /* 修复 Safari 的 aspect-ratio 溢出 */
}
```

---

## 问题 3: React 中使用报错

### 症状
- 属性不生效
- `className` 无效
- 事件无法监听

### 原因
- Web Components 与 React 属性系统差异
- React 对自定义元素的处理方式不同

### 解决方案

**方案 1: 使用正确的属性名**
```jsx
// ❌ 错误：React 风格
<media-play-button className="my-button" mediaPaused={true} />

// ✅ 正确：Web Components 风格
<media-play-button class="my-button" mediapaused="true" />
```

**方案 2: 使用 React 包装器**
```jsx
import { MediaController, MediaPlayButton } from 'media-chrome/react';

// ✅ 推荐：使用 React 包装器
<MediaController>
  <video slot="media" src="video.mp4" />
  <MediaPlayButton />
</MediaController>
```

**方案 3: 事件监听**
```jsx
// ❌ 错误
<media-controller onMediaplayrequest={handlePlay} />

// ✅ 正确：使用 ref 和 addEventListener
const controllerRef = useRef();

useEffect(() => {
  controllerRef.current?.addEventListener('mediaplayrequest', handlePlay);
  return () => {
    controllerRef.current?.removeEventListener('mediaplayrequest', handlePlay);
  };
}, []);

<media-controller ref={controllerRef}>
```

---

## 问题 4: 控件无法控制媒体

### 症状
- 点击播放按钮无反应
- 时间轴无法拖动
- 音量控制失效

### 原因
- 媒体元素未正确关联控制器
- `slot="media"` 属性缺失
- 控件不在控制器作用域内

### 解决方案

**方案 1: 确保 slot 属性**
```html
<!-- ✅ 正确：使用 slot="media" -->
<media-controller>
  <video slot="media" src="video.mp4"></video>
  <media-play-button></media-play-button>
</media-controller>

<!-- ❌ 错误：缺少 slot 属性 -->
<media-controller>
  <video src="video.mp4"></video> <!-- 不会关联 -->
</media-controller>
```

**方案 2: 外部控件关联**
```html
<!-- 外部控件需要显式关联 -->
<media-controller id="my-controller">
  <video slot="media" src="video.mp4"></video>
</media-controller>

<!-- 使用 mediacontroller 属性关联 -->
<media-play-button mediacontroller="my-controller"></media-play-button>
```

**方案 3: 检查嵌套关系**
```html
<!-- ✅ 正确：控件嵌套在控制器内 -->
<media-controller>
  <video slot="media" src="video.mp4"></video>
  <media-control-bar>
    <media-play-button></media-play-button>
  </media-control-bar>
</media-controller>

<!-- ❌ 错误：控件在控制器外部且未关联 -->
<media-controller>
  <video slot="media" src="video.mp4"></video>
</media-controller>
<media-play-button></media-play-button> <!-- 无法控制 -->
```

---

## 问题 5: 移动端播放异常

### 症状
- iOS 自动全屏播放
- Android 播放器样式异常
- 触摸事件冲突

### 解决方案

**方案 1: iOS 内联播放**
```html
<!-- 添加 playsinline 属性 -->
<video slot="media" src="video.mp4" playsinline></video>
```

**方案 2: 禁用 iOS 自动全屏**
```html
<!-- 在 video 元素上添加 -->
<video
  slot="media"
  src="video.mp4"
  playsinline
  webkit-playsinline
  x5-video-player-type="h5"
  x5-video-player-fullscreen="true">
</video>
```

**方案 3: 触摸事件优化**
```css
/* 防止双击缩放 */
media-controller {
  touch-action: manipulation;
}

/* 优化触摸响应 */
media-control-bar * {
  touch-action: manipulation;
}
```

---

## 问题 6: 全屏功能异常

### 症状
- 全屏按钮不工作
- 全屏后控件消失
- iOS 全屏问题

### 解决方案

**方案 1: 检查浏览器权限**
```javascript
// 检查全屏 API 是否可用
if (!document.fullscreenEnabled) {
  console.log('Fullscreen not supported');
}
```

**方案 2: iOS 全屏处理**
```html
<!-- iOS 需要特殊处理 -->
<video
  slot="media"
  src="video.mp4"
  playsinline
  webkit-playsinline>
</video>
```

**方案 3: 监听全屏状态**
```javascript
const controller = document.querySelector('media-controller');

controller.addEventListener('mediafullscreenchange', (e) => {
  console.log('Fullscreen:', e.detail);
});
```

---

## 问题 7: 时间轴不显示进度

### 症状
- 时间轴始终为 0
- 无法拖动
- 缓冲进度不显示

### 原因
- 视频元数据未加载
- `preload` 设置不正确
- CORS 问题

### 解决方案

**方案 1: 等待元数据加载**
```javascript
const video = document.querySelector('video');

video.addEventListener('loadedmetadata', () => {
  console.log('Duration:', video.duration);
});
```

**方案 2: 正确设置 preload**
```html
<!-- 加载元数据 -->
<video slot="media" src="video.mp4" preload="metadata"></video>

<!-- 完全加载 -->
<video slot="media" src="video.mp4" preload="auto"></video>
```

**方案 3: 检查 CORS**
```html
<!-- 添加 crossorigin 属性 -->
<video slot="media" src="video.mp4" crossorigin></video>

<!-- 服务器需要配置 CORS 头 -->
<!-- Access-Control-Allow-Origin: * -->
```

---

## 问题 8: 内存泄漏

### 症状
- 频繁创建/销毁播放器后内存占用过高
- 页面性能下降
- 浏览器崩溃

### 解决方案

**方案 1: React 清理资源**
```jsx
useEffect(() => {
  const video = document.querySelector('video');
  
  return () => {
    // 暂停播放
    video.pause();
    // 清空源
    video.src = '';
    // 加载空源
    video.load();
  };
}, []);
```

**方案 2: 手动清理事件监听器**
```javascript
const controller = document.querySelector('media-controller');
const handler = () => console.log('Play');

// 添加监听
controller.addEventListener('mediaplayrequest', handler);

// 清理
controller.removeEventListener('mediaplayrequest', handler);
```

**方案 3: 使用内存泄漏测试工具**
参考 `examples/memory-leak-test.html` 进行测试。

---

## 问题 9: 字幕不显示

### 症状
- 字幕按钮不出现
- 字幕无法切换
- VTT 文件加载失败

### 解决方案

**方案 1: 正确添加字幕轨道**
```html
<video slot="media" src="video.mp4">
  <!-- 添加字幕 -->
  <track kind="captions" label="English" srclang="en" src="captions.vtt" default>
  <track kind="subtitles" label="中文" srclang="zh" src="subtitles-zh.vtt">
</video>
```

**方案 2: 检查 VTT 格式**
```vtt
WEBVTT

00:00:00.000 --> 00:00:05.000
First subtitle line

00:00:05.000 --> 00:00:10.000
Second subtitle line
```

**方案 3: CORS 问题**
```html
<!-- 添加 crossorigin -->
<video slot="media" src="video.mp4" crossorigin>
  <track kind="captions" src="https://other-domain.com/captions.vtt">
</video>
```

---

## 问题 10: 浏览器兼容性问题

### 症状
- 旧浏览器不支持
- 不同浏览器表现不一致

### 解决方案

**方案 1: 检查浏览器支持**
```javascript
// 检查 Web Components 支持
if (!window.customElements) {
  console.log('Web Components not supported');
  // 加载 polyfill 或显示提示
}
```

**方案 2: 使用 polyfill（不推荐）**
```html
<script src="https://unpkg.com/@webcomponents/webcomponentsjs@2/webcomponents-loader.js"></script>
```

**方案 3: 降级方案**
```html
<media-controller>
  <video slot="media" src="video.mp4" controls>
    <!-- 如果 Media Chrome 加载失败，显示原生控件 -->
    您的浏览器不支持 Web Components
  </video>
</media-controller>

<script>
  // 检测并降级
  if (!window.customElements) {
    document.querySelectorAll('media-controller').forEach(el => {
      const video = el.querySelector('video');
      if (video) {
        video.setAttribute('controls', '');
      }
      el.style.display = 'none';
    });
  }
</script>
```

---

## 调试技巧

### 1. 控制台检查状态
```javascript
const controller = document.querySelector('media-controller');
console.log('State:', {
  paused: controller.medapaused,
  volume: controller.mediavolume,
  time: controller.mediatime,
  duration: controller.mediaduration
});
```

### 2. 监听所有事件
```javascript
const controller = document.querySelector('media-controller');

const allEvents = [
  'mediaplayrequest', 'mediapauserequest',
  'mediamuterequest', 'mediavolumerequest',
  'mediapausedchange', 'mediavolumechange',
  'mediatimeupdate', 'mediadurationchange'
];

allEvents.forEach(event => {
  controller.addEventListener(event, (e) => {
    console.log(event, e.detail);
  });
});
```

### 3. 检查组件定义
```javascript
// 检查所有组件是否已定义
const components = [
  'media-controller',
  'media-play-button',
  'media-mute-button'
];

components.forEach(name => {
  console.log(`${name}: ${!!customElements.get(name)}`);
});
```

---

## 快速诊断清单

遇到问题时，按以下顺序检查：

1. [ ] JavaScript 是否正确引入
2. [ ] `slot="media"` 属性是否存在
3. [ ] `crossorigin` 和 `playsinline` 是否添加
4. [ ] CSS 宽高比是否设置
5. [ ] 浏览器控制台是否有错误
6. [ ] 网络请求是否成功（视频、字幕、缩略图）
7. [ ] 事件监听器是否正确绑定
8. [ ] React/Vue 等框架是否正确配置

---

## 常见错误信息

| 错误信息 | 原因 | 解决方案 |
|---------|------|----------|
| `customElements is not defined` | 浏览器不支持 | 使用 polyfill 或降级 |
| `media-controller is not defined` | 组件未加载 | 检查 script 引入 |
| `VIDEOJS: ERROR` | Video.js 错误 | 检查视频源和配置 |
| `HLS.js error` | HLS 流问题 | 检查 M3U8 文件和 CORS |
| `Failed to load resource` | 资源加载失败 | 检查 URL 和 CORS |
