# Media Chrome 架构设计

## 核心理念

### 1. 元素应该像原生 HTML

Media Chrome 的设计遵循 [HTML 设计原则](https://www.w3.org/TR/design-principles/)，让 Web Components 感觉像原生 HTML 元素。

### 2. 元素命名一致性

- 前缀 `media-` 用于作用域
- 后缀表示主要交互类型：
  - `-button` - 按钮控件
  - `-range` - 滑块控件
  - `-image` - 图片元素
  - `-display` - 状态显示
  - `-container` - 纯布局容器
  - `-bar` - 特定布局名称

### 3. 元素独立可用

每个 UI 元素都可以独立使用，就像 HTML Button 可以独立于 Form 使用。

### 4. 单向数据流兼容

兼容 React 等框架的"单向数据流"模式。

### 5. 事件用于用户操作，属性用于媒体状态

- 控件发出事件请求状态变更
- media-controller 通过属性更新 UI 状态

---

## 架构图

### 通过嵌套关联

```
┌─────────────────────────────────────────────────┐
│              <media-controller>                  │
│  ┌───────────────────────────────────────────┐  │
│  │              Media State                   │  │
│  │   (paused, muted, time, volume, etc.)     │  │
│  └───────────────────────────────────────────┘  │
│                      │                          │
│         ┌────────────┼────────────┐             │
│         ▼            ▼            ▼             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │  Button  │ │  Range   │ │ Display  │       │
│  │          │ │          │ │          │       │
│  └──────────┘ └──────────┘ └──────────┘       │
│                      │                          │
│         ┌────────────┼────────────┐             │
│         ▼            ▼            ▼             │
│  ┌──────────┐                              ┌────┴────┐
│  │ Request  │  ─────── Events ──────────▶  │  Media  │
│  │ Events   │                              │ Element │
│  └──────────┘                              └─────────┘
│                      │                          │
│                      ▼                          │
│              ┌─────────────┐                   │
│              │   State     │  ◀── Props ──────┘
│              │  Attributes │                   │
│              └─────────────┘                   │
└─────────────────────────────────────────────────┘
```

### 通过 ID 关联

```
┌─────────────────────────┐
│   <media-controller>    │
│         id="mc"         │
│  ┌───────────────────┐  │
│  │   <video>         │  │
│  │   slot="media"    │  │
│  └───────────────────┘  │
└─────────────────────────┘
           │
           │  mediacontroller="mc"
           ▼
┌─────────────────────────┐
│  <media-play-button>    │
│  mediacontroller="mc"   │
└─────────────────────────┘
```

---

## 事件流

### 发送（Sending）

控件通过 `MediaUIEvents` 发送用户操作请求：

```javascript
// 用户点击播放按钮
mediaPlayButton.dispatchEvent(new CustomEvent('mediaplayrequest', { bubbles: true }));

// 事件冒泡到 media-controller
mediaController 接收事件并调用媒体元素 API
```

### 接收（Receiving）

media-controller 通过 `MediaUIAttributes` 更新控件状态：

```javascript
// media-controller 设置属性
mediaPlayButton.setAttribute('mediapaused', '');

// 控件根据属性更新 UI
```

---

## 状态接收器

### Web Components

原生 Media Chrome 组件自动接收状态：

```javascript
class MediaPlayButton extends MediaChromeButton {
  static get observedAttributes() {
    return [...super.observedAttributes, 'mediapaused'];
  }
}
```

### 简单 HTML 元素

通过 `mediachromeattributes` 属性声明要接收的状态：

```html
<div mediachromeattributes="mediapaused mediacurrenttime">
  自定义状态接收器
</div>
```

---

## 关联元素

### 嵌套方式（推荐）

控件嵌套在 `<media-controller>` 内：

```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  <media-play-button></media-play-button>
</media-controller>
```

### ID 关联方式

控件在 `<media-controller>` 外部：

```html
<media-controller id="my-ctrl">
  <video slot="media"></video>
</media-controller>

<media-play-button mediacontroller="my-ctrl"></media-play-button>
```

---

## 核心组件职责

### media-controller

- 接收控件发出的请求事件
- 调用媒体元素的 API
- 监听媒体元素状态变化
- 更新控件的状态属性

### 媒体元素

- 实际的媒体播放（video/audio）
- 触发原生媒体事件
- 提供 HTMLMediaElement API

### 控件组件

- 发出用户操作请求事件
- 接收状态属性更新
- 更新 UI 显示

---

## 生命周期

### 组件初始化

```javascript
connectedCallback() {
  // 1. 关联 media-controller
  this.#mediaController = this.closest('media-controller');
  
  // 2. 或通过 mediacontroller 属性查找
  if (!this.#mediaController && this.hasAttribute('mediacontroller')) {
    const id = this.getAttribute('mediacontroller');
    this.#mediaController = document.getElementById(id);
  }
  
  // 3. 注册为关联元素
  this.#mediaController?.associateElement?.(this);
}
```

### 状态更新

```javascript
attributeChangedCallback(attrName, oldValue, newValue) {
  // 根据状态属性更新 UI
  if (attrName === 'mediapaused') {
    this.#updateUI(newValue !== null);
  }
}
```

### 清理

```javascript
disconnectedCallback() {
  // 取消关联
  this.#mediaController?.unassociateElement?.(this);
}
```

---

## 扩展点

### 自定义媒体元素

实现 HTMLMediaElement API：

```javascript
class MyCustomVideo extends HTMLElement {
  get paused() { return this.#paused; }
  
  play() {
    this.#paused = false;
    this.dispatchEvent(new Event('play'));
  }
  
  pause() {
    this.#paused = true;
    this.dispatchEvent(new Event('pause'));
  }
}

customElements.define('my-video', MyCustomVideo);
```

使用：

```html
<media-controller>
  <my-video slot="media"></my-video>
</media-controller>
```

### 自定义控件

继承基础类：

```javascript
import { MediaChromeButton } from 'media-chrome';

class MyPlayButton extends MediaChromeButton {
  static get observedAttributes() {
    return [...super.observedAttributes, 'mediapaused'];
  }
  
  constructor() {
    super();
    this.addEventListener('click', () => {
      this.dispatchEvent(new CustomEvent('mediaplayrequest', { bubbles: true }));
    });
  }
}
```

---

## 设计原则总结

1. **分离关注点**
   - 媒体层：播放控制
   - 控制层：状态管理
   - UI 层：用户交互

2. **组合优于继承**
   - 组件职责单一
   - 灵活组合

3. **声明式 UI**
   - 使用属性表达状态
   - CSS 友好

4. **渐进增强**
   - 原生 HTML 媒体为基础
   - Media Chrome 作为增强层

5. **框架无关**
   - 标准 Web Components
   - 可与任何框架集成
