# Media PIP Button

## 组件概述

画中画按钮，切换画中画模式。图标会根据 PiP 状态自动变化。

> 注意：画中画功能并非所有浏览器都支持。主要支持 Chrome、Edge、Safari（macOS）。

## Slots

| Slot | 说明 |
|------|------|
| `enter` | 进入画中画图标 |
| `exit` | 退出画中画图标 |
| `icon` | 单一元素（适合动画过渡） |

## 状态属性

| 属性 | 说明 |
|------|------|
| `mediaispip` | 是否在画中画模式 |
| `mediapipunavailable` | 画中画是否不可用 |

## 基础用法

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted></video>
  <media-pip-button></media-pip-button>
</media-controller>
```

## 最佳实践

### 1. PiP 不可用时隐藏

```css
media-pip-button[mediapipunavailable] {
  display: none;
}
```

### 2. PiP 模式时高亮

```css
media-pip-button[mediaispip] {
  --media-icon-color: #44aaff;
}
```

### 3. JavaScript 监听 PiP 事件

```javascript
const controller = document.querySelector('media-controller');
const video = controller.querySelector('video');

// 进入 PiP
video.requestPictureInPicture();

// 退出 PiP
document.exitPictureInPicture();

// 监听 PiP 变化
video.addEventListener('enterpictureinpicture', () => {
  console.log('进入画中画');
});

video.addEventListener('leavepictureinpicture', () => {
  console.log('退出画中画');
});
```

## 踩坑经验

### 坑1：Firefox 不支持 PiP API

**问题**：在 Firefox 上，画中画按钮无效。

**原因**：Firefox 有自己的画中画实现（通过 `mozRequestPictureInPicture()`），不使用标准 API。

**解决方案**：检测并隐藏按钮：
```css
media-pip-button[mediapipunavailable] {
  display: none;
}
```

### 坑2：必须 playsinline 才能使用 PiP

**问题**：点击 PiP 按钮后报错。

**解决方案**：
```html
<video slot="media" src="video.mp4" playsinline></video>
```

### 坑3：PiP 中媒体控制器状态不同步

**问题**：在 PiP 窗口中播放/暂停后，主页面上的控件状态不更新。

**原因**：这是浏览器原生行为，PiP 窗口有自己独立的控件。

**解决方案**：可以通过监听 `play`/`pause` 事件来同步状态。

### 坑4：iOS Safari 对 PiP 的限制

**问题**：在 iOS Safari 上 PiP 不可用。

**原因**：iOS Safari 对 PiP 的支持有限制，通常需要在视频播放中才能触发。

**解决方案**：自动隐藏不可用的按钮即可。