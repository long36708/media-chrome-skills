# Media Chrome 最佳实践

## 架构设计原则

### 1. 渐进增强
- 确保在没有 JavaScript 时也能显示基本内容
- 使用 `<video>` 和 `<audio>` 原生能力作为基础
- Media Chrome 作为增强层

### 2. 关注点分离
- **媒体层**：video/audio 元素负责媒体播放
- **控制层**：media-controller 管理状态和事件
- **UI 层**：控制组件负责用户交互
- **样式层**：CSS 变量控制外观

### 3. 组合优于继承
- 使用组件组合构建播放器
- 每个组件职责单一
- 灵活组合满足不同需求

---

## 性能优化

### 1. 防止布局偏移（CLS）

**问题：** 页面加载时播放器位置跳动，影响用户体验和 SEO

**解决方案：**

```css
/* 设置固定宽高比 */
media-controller:not([audio]) {
  display: block;
  max-width: 960px;
  aspect-ratio: 16 / 9;
  background: #000;
}

/* 音频播放器固定宽度 */
media-controller[audio] {
  display: block;
  width: 100%;
  max-width: 600px;
}
```

**修复 Safari 溢出问题：**
```css
video {
  width: 100%;
  height: fit-content;
}
```

### 2. 按需加载控件

**隐藏不可用的控件：**
```css
/* 自动隐藏不支持的功能 */
media-airplay-button[mediaairplayunavailable],
media-cast-button[mediacastunavailable],
media-pip-button[mediapipunavailable] {
  display: none;
}
```

**响应式控件：**
```css
/* 小屏幕隐藏次要控件 */
@media (max-width: 640px) {
  media-volume-range {
    display: none;
  }
  
  media-pip-button {
    display: none;
  }
}
```

### 3. 延迟加载

**预加载策略：**
```html
<!-- 只预加载元数据 -->
<video slot="media" src="video.mp4" preload="metadata" poster="poster.jpg"></video>

<!-- 完全不预加载 -->
<video slot="media" src="video.mp4" preload="none"></video>
```

**懒加载播放器：**
```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      // 进入视口时加载播放器
      loadPlayer(entry.target);
      observer.unobserve(entry.target);
    }
  });
});

document.querySelectorAll('media-controller').forEach(el => {
  observer.observe(el);
});
```

### 4. 优化时间轴动画

**时间轴内置优化：**
- 仅在播放时更新动画
- 使用 `requestAnimationFrame`
- 元素不可见时停止更新

**自定义优化：**
```javascript
// 确保播放器可见时才更新
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    const timeRange = entry.target.querySelector('media-time-range');
    if (entry.isIntersecting) {
      timeRange.removeAttribute('noanim');
    } else {
      timeRange.setAttribute('noanim', '');
    }
  });
});
```

---

## 可访问性（a11y）

### 1. 键盘导航

**内置快捷键：**
- `Space/K` - 播放/暂停
- `M` - 静音
- `F` - 全屏
- `←/→` - 快退/快进
- `↑/↓` - 音量增/减
- `C` - 切换字幕

**自定义快捷键：**
```html
<!-- 禁用特定快捷键 -->
<media-controller hotkeys="nospace noarrowleft noarrowright"></media-controller>

<!-- 自定义偏移量 -->
<media-controller
  keyboardforwardseekoffset="15"
  keyboardbackwardseekoffset="5">
</media-controller>
```

### 2. ARIA 支持

**所有按钮内置 ARIA 标签：**
```html
<media-play-button aria-label="播放"></media-play-button>
<media-mute-button aria-label="静音"></media-mute-button>
```

**自定义标签：**
```html
<media-play-button aria-label="播放视频"></media-play-button>
```

### 3. 屏幕阅读器支持

**提供描述性内容：**
```html
<media-controller aria-label="视频播放器">
  <video slot="media" src="video.mp4" title="产品演示视频"></video>
  <!-- 控件 -->
</media-controller>
```

### 4. 焦点管理

**清晰的焦点指示：**
```css
media-controller *:focus {
  outline: 2px solid var(--media-primary-color);
  outline-offset: 2px;
}
```

---

## 框架集成

### React

**使用原生 Web Components：**
```jsx
function VideoPlayer() {
  return (
    <media-controller>
      <video slot="media" src="video.mp4" playsinline />
      <media-control-bar>
        <media-play-button />
        <media-mute-button />
        <media-time-range />
        <media-fullscreen-button />
      </media-control-bar>
    </media-controller>
  );
}
```

**注意事项：**
- 使用 `class=` 而非 `className=`
- 使用小写属性名 `mediapaused=` 而非 `mediaPaused=`
- 事件使用 `onMediaplayrequest=` 格式

**使用 React 包装器：**
```jsx
import { 
  MediaController, 
  MediaPlayButton,
  MediaMuteButton 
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

**优势：**
- 完全符合 React 习惯
- 支持 TypeScript 类型
- 支持 hooks

### Vue

**原生使用：**
```vue
<template>
  <media-controller>
    <video slot="media" :src="videoSrc" playsinline></video>
    <media-control-bar>
      <media-play-button></media-play-button>
      <media-mute-button></media-mute-button>
      <media-time-range></media-time-range>
      <media-fullscreen-button></media-fullscreen-button>
    </media-control-bar>
  </media-controller>
</template>

<script>
export default {
  data() {
    return {
      videoSrc: 'video.mp4'
    };
  }
};
</script>
```

**注意事项：**
- Vue 会尝试解析自定义元素，可能需要配置
- 在 `vite.config.js` 中配置：
```javascript
export default {
  vue: {
    template: {
      compilerOptions: {
        isCustomElement: (tag) => tag.startsWith('media-')
      }
    }
  }
};
```

### Angular

**配置自定义元素：**
```typescript
// app.module.ts
import { CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';

@NgModule({
  schemas: [CUSTOM_ELEMENTS_SCHEMA]
})
export class AppModule {}
```

**使用：**
```html
<media-controller>
  <video slot="media" [src]="videoSrc" playsinline></video>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-mute-button></media-mute-button>
  </media-control-bar>
</media-controller>
```

---

## 内存管理

### 1. 正确清理资源

**React 示例：**
```jsx
useEffect(() => {
  const controller = document.querySelector('media-controller');
  const video = document.querySelector('video');
  
  return () => {
    // 清理事件监听器
    controller.removeEventListener('mediaplayrequest', handlePlay);
    // 暂停视频
    video.pause();
    // 释放资源
    video.src = '';
  };
}, []);
```

### 2. 避免内存泄漏

**检查组件是否已断开连接：**
```javascript
// 组件内部会自动处理
disconnectedCallback() {
  this.disable();
  this.#mediaController?.unassociateElement?.(this);
  this.removeEventListener('click', this.#clickListener);
}
```

### 3. 测试内存泄漏

参考 `examples/memory-leak-test.html` 进行测试。

---

## 调试技巧

### 1. 检查状态

```javascript
const controller = document.querySelector('media-controller');

// 查看所有状态
console.log('Paused:', controller.medapaused);
console.log('Volume:', controller.mediavolume);
console.log('Time:', controller.mediatime);
console.log('Duration:', controller.mediaduration);
```

### 2. 监听事件

```javascript
// 监听所有请求事件
const requestEvents = [
  'mediaplayrequest',
  'mediapauserequest',
  'mediamuterequest',
  'mediavolumerequest',
  'mediaseekrequest'
];

requestEvents.forEach(event => {
  controller.addEventListener(event, (e) => {
    console.log(event, e.detail);
  });
});
```

### 3. 检查 Web Components 定义

```javascript
// 检查组件是否已定义
console.log('media-controller defined:', customElements.get('media-controller'));

// 等待组件定义
customElements.whenDefined('media-controller').then(() => {
  console.log('media-controller is ready');
});
```

---

## 安全考虑

### 1. CORS 配置

**服务器端：**
```
Access-Control-Allow-Origin: https://yourdomain.com
Access-Control-Allow-Methods: GET
Access-Control-Allow-Headers: Range
```

**客户端：**
```html
<video slot="media" src="video.mp4" crossorigin></video>
```

### 2. 内容安全策略（CSP）

```
Content-Security-Policy: 
  default-src 'self';
  script-src 'self' 'unsafe-inline' 'unsafe-evals' https://cdn.jsdelivr.net;
  media-src 'self' https://stream.mux.com;
```

---

## 国际化

### 1. 多语言标签

```html
<media-controller>
  <media-control-bar>
    <media-play-button>
      <span slot="play">播放</span>
      <span slot="pause">暂停</span>
    </media-play-button>
  </media-control-bar>
</media-controller>
```

### 2. 使用 i18n 属性

参考 `examples/internationalization.html`。

---

## 最佳实践清单

### 开发前
- [ ] 确定支持的浏览器范围
- [ ] 确定需要的功能（视频/音频、控件、主题）
- [ ] 确定媒体源类型（HTML5、HLS、YouTube 等）

### 开发中
- [ ] 设置固定宽高比防止布局偏移
- [ ] 添加 `crossorigin` 和 `playsinline` 属性
- [ ] 使用 CSS 变量定制样式
- [ ] 按需显示/隐藏控件
- [ ] 添加 ARIA 标签
- [ ] 测试键盘导航

### 开发后
- [ ] 测试多浏览器兼容性
- [ ] 测试移动端表现
- [ ] 测试无障碍访问
- [ ] 性能测试（CLS、LCP）
- [ ] 内存泄漏测试
