# Media Context Menu

## 组件概述

可自定义的上下文菜单组件，用于在视频元素上右键点击时显示自定义菜单项。常见用途包括"复制视频链接"、归属链接或其他媒体相关操作。

> 需要额外导入菜单模块：
> ```js
> import "media-chrome";
> import "media-chrome/menu";
> ```

## 基础用法

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted></video>
  
  <media-context-menu>
    <media-context-menu-item>
      <a href="https://example.com" target="_blank">访问官网</a>
    </media-context-menu-item>
    <media-context-menu-item>
      <button invoke="copy">复制视频链接</button>
      <input slot="copy" type="hidden" value="https://example.com/video.mp4">
    </media-context-menu-item>
  </media-context-menu>
</media-controller>
```

## 菜单项类型

### 链接项
```html
<media-context-menu-item>
  <a href="https://example.com" target="_blank">链接文本</a>
</media-context-menu-item>
```

### 复制项
使用 `invoke="copy"` 触发复制功能：
```html
<media-context-menu-item>
  <button invoke="copy">复制视频链接</button>
  <input slot="copy" type="hidden" value="https://example.com/video.mp4">
</media-context-menu-item>
```

### 自定义项
可以放任意 HTML 元素：
```html
<media-context-menu-item>
  <button onclick="shareVideo()">分享视频</button>
</media-context-menu-item>
```

### 嵌套媒体循环按钮
```html
<media-context-menu>
  <media-context-menu-item>
    <media-loop-button></media-loop-button>
  </media-context-menu-item>
</media-context-menu>
```

## 最佳实践

### 1. 多功能上下文菜单

```html
<media-context-menu>
  <!-- 播放控制 -->
  <media-context-menu-item>
    <media-loop-button></media-loop-button>
  </media-context-menu-item>
  
  <!-- 分隔 -->
  <hr>
  
  <!-- 链接 -->
  <media-context-menu-item>
    <a href="https://example.com" target="_blank">访问官网</a>
  </media-context-menu-item>
  
  <!-- 复制 -->
  <media-context-menu-item>
    <button invoke="copy">复制视频链接</button>
    <input slot="copy" type="hidden" value="https://example.com/video.mp4">
  </media-context-menu-item>
</media-context-menu>
```

### 2. 动态生成复制链接

```javascript
const video = document.querySelector('video');
const copyInput = document.querySelector('input[slot="copy"]');

// 动态更新复制内容
copyInput.value = window.location.href;

// 监听时间变化，生成带时间戳的链接
video.addEventListener('timeupdate', () => {
  const time = Math.floor(video.currentTime);
  copyInput.value = `${window.location.href}?t=${time}`;
});
```

## 踩坑经验

### 坑1：需要额外导入菜单模块

**问题**：使用 `<media-context-menu>` 后没有任何效果。

**原因**：菜单组件不在主包中，需要额外导入。

**解决方案**：
```js
import "media-chrome";
import "media-chrome/menu";
```

### 坑2：右键菜单不弹出

**问题**：右键点击视频时没有出现自定义菜单，而是浏览器默认菜单。

**原因**：context-menu 组件需要在 media-controller 内部。

**解决方案**：确保结构正确：
```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  <!-- context-menu 必须在 controller 内 -->
  <media-context-menu>
    <media-context-menu-item>...</media-context-menu-item>
  </media-context-menu>
</media-controller>
```

### 坑3：复制功能在 HTTPS 环境外不可用

**问题**：`invoke="copy"` 复制功能不工作。

**原因**：Clipboard API 要求安全上下文（HTTPS 或 localhost）。

**解决方案**：确保在 HTTPS 环境下使用，或提供降级方案。