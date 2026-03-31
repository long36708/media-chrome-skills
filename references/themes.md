# Media Chrome 主题系统

## 主题概述

Media Chrome 提供灵活的主题系统，支持两种主题方式：
1. **CSS 变量主题** - 通过 CSS 变量定制控件外观
2. **`<media-theme>` 模板主题** - 通过 `<template>` 创建可移植的完整播放器主题，支持变量、条件、片段等高级特性

---

## `<media-theme>` 模板主题（推荐用于第三方分发）

### 引入

```js
import "media-chrome";
import "media-chrome/media-theme-element";
```

### 基础用法

`<media-theme>` 是一个模板渲染器，通过 `<template>` 定义播放器结构，通过 `template` 属性关联。

```html
<template id="hello-theme">Hello world</template>
<media-theme template="hello-theme"></media-theme>
```

### 创建播放器主题

在模板中使用 `<slot name="media" slot="media">` 转发媒体元素到 media-controller：

```html
<template id="tiny-theme">
  <media-controller>
    <slot name="media" slot="media"></slot>
    <media-control-bar>
      <media-play-button></media-play-button>
    </media-control-bar>
  </media-controller>
</template>

<media-theme template="tiny-theme">
  <video
    slot="media"
    src="https://stream.mux.com/A3VXy02VoUinw01pwyomEO3bHnG4P32xzV7u1j1FSzjNg/high.mp4"
  ></video>
</media-theme>
```

### 模板变量

通过 HTML 属性传入变量，在模板中使用 `{{variableName}}` 引用。支持 `??` 提供默认值。

```html
<template id="vars-theme">
  <media-controller>
    <slot name="media" slot="media"></slot>
    <media-text-display slot="top-chrome">
      {{videotitle ?? 'Unknown video title'}}
    </media-text-display>
    <media-text-display slot="top-chrome">
      {{username ?? 'Unknown username'}}
    </media-text-display>
  </media-controller>
</template>

<media-theme template="vars-theme" username="bobbytables">
  <video
    slot="media"
    src="video.mp4"
  ></video>
</media-theme>
```

**注意：** 避免使用原生 HTML 属性名作为变量（如 `title`、`style`），用 `videotitle` 替代。

**带连字符的属性名会转为 camelCase：** `song-title` → `{{songTitle}}`

### 特殊变量（自动可用）

| 变量名 | 说明 |
|--------|------|
| `streamtype` | 流类型：`"on-demand"` 或 `"live"` |
| `targetlivewindow` | 直播回看窗口时长 |
| `audio` | 是否为音频模式 |
| `breakpointsm` | 是否达到 sm 断点 |
| `breakpointmd` | 是否达到 md 断点 |
| `breakpointlg` | 是否达到 lg 断点 |
| `breakpointxl` | 是否达到 xl 断点 |

断点变量是叠加的：达到 md 时，sm 和 md 都为 true。

### Partials（模板片段）

通过 `<template partial="Name">` 定义可复用片段，用 `{{>Name}}` 引用。

```html
<template partial="PlayButton">
  <media-play-button></media-play-button>
</template>

<!-- 使用片段 -->
<template id="my-theme">
  <media-controller>
    <slot name="media" slot="media"></slot>
    <media-control-bar>
      {{>PlayButton}}
    </media-control-bar>
  </media-controller>
</template>
```

### Conditionals（条件渲染）

通过 `<template if="condition">` 实现条件渲染。支持等值比较和空值检查。

```html
<!-- 等值检查 -->
<template if="streamtype == 'on-demand'">
  <media-text-display>{{title}}</media-text-display>
</template>

<!-- 空值检查（有值时渲染） -->
<template if="audio">
  <!-- 音频模式专用布局 -->
</template>

<!-- 否定检查 -->
<template if="audio == null">
  <!-- 视频模式布局 -->
</template>
```

### 响应式主题示例

结合条件、断点和变量，创建一个主题同时支持音频/视频、不同尺寸：

```html
<template id="multi-theme">
  <style>
    .spacer {
      flex-grow: 1;
      background-color: var(--media-control-background, rgba(20, 20, 30, 0.7));
    }
  </style>
  <media-controller breakpoints="sm:384 md:576" audio="{{audio}}">
    <slot name="media" slot="media"></slot>

    <!-- 音频布局 -->
    <template if="audio">
      <template if="streamtype == 'on-demand'">
        <media-control-bar>
          <media-play-button></media-play-button>
          <media-time-display showduration></media-time-display>
          <media-time-range></media-time-range>
          <media-playback-rate-button></media-playback-rate-button>
          <media-mute-button></media-mute-button>
          <media-volume-range></media-volume-range>
        </media-control-bar>
      </template>
    </template>

    <!-- 视频布局 -->
    <template if="audio == null">
      <template if="streamtype == 'on-demand'">
        <!-- 小屏：紧凑布局 -->
        <template if="!breakpointsm">
          <media-control-bar>
            <media-play-button></media-play-button>
            <media-mute-button></media-mute-button>
            <div class="spacer"></div>
            <media-time-display></media-time-display>
            <media-playback-rate-button></media-playback-rate-button>
            <media-fullscreen-button></media-fullscreen-button>
          </media-control-bar>
        </template>
        <!-- 中屏：居中按钮 + 底部控件 -->
        <template if="breakpointsm">
          <template if="!breakpointmd">
            <div slot="centered-chrome">
              <media-play-button></media-play-button>
            </div>
            <media-control-bar>
              <media-mute-button></media-mute-button>
              <media-time-display></media-time-display>
              <media-time-range></media-time-range>
              <media-duration-display></media-duration-display>
              <media-playback-rate-button></media-playback-rate-button>
              <media-fullscreen-button></media-fullscreen-button>
            </media-control-bar>
          </template>
        </template>
        <!-- 大屏：完整控件 -->
        <template if="breakpointmd">
          <media-control-bar>
            <media-play-button></media-play-button>
            <media-mute-button></media-mute-button>
            <media-volume-range></media-volume-range>
            <media-time-display></media-time-display>
            <media-time-range></media-time-range>
            <media-duration-display></media-duration-display>
            <media-playback-rate-button></media-playback-rate-button>
            <media-fullscreen-button></media-fullscreen-button>
          </media-control-bar>
        </template>
      </template>
    </template>
  </media-controller>
</template>
```

**使用音频模式：**
```html
<media-theme template="multi-theme" audio mediatitle="My audio title">
  <audio slot="media" src="audio.mp3"></audio>
</media-theme>
```

**使用视频模式：**
```html
<media-theme template="multi-theme" mediatitle="My video title">
  <video slot="media" src="video.mp4"></video>
</media-theme>
```

### 自定义 Slot

允许主题用户插入自定义 HTML 到指定区域：

```html
<template id="my-slots-theme">
  <media-controller>
    <slot name="media" slot="media"></slot>
    <slot name="cta" slot="centered-chrome"></slot>
  </media-controller>
</template>

<media-theme template="my-slots-theme">
  <video slot="media" src="video.mp4"></video>
  <a slot="cta" href="/buy" class="button">Buy my course!</a>
</media-theme>
```

> 自定义 slot 中的元素存在于 light DOM，可使用父页面样式。

### 通过 NPM 分享主题

```js
// media-theme-tiny.js
import { MediaThemeElement } from 'media-chrome/dist/media-theme-element.js';

const template = document.createElement('template');
template.innerHTML = `
  <media-controller>
    <slot name="media" slot="media"></slot>
    <media-control-bar>
      <media-play-button></media-play-button>
    </media-control-bar>
  </media-controller>
`;

class MediaThemeTiny extends MediaThemeElement {
  static template = template;
}

if (!globalThis.customElements.get('media-theme-tiny')) {
  globalThis.customElements.define('media-theme-tiny', MediaThemeTiny);
}

export default MediaThemeTiny;
```

```html
<script type="module" src="./media-theme-tiny.js"></script>

<media-theme-tiny>
  <video slot="media" src="video.mp4"></video>
</media-theme-tiny>
```

---

## CSS 变量主题

### 基础主题定制

```css
media-controller {
  /* 主要颜色 */
  --media-primary-color: #0078ff;
  --media-text-color: #ffffff;
  --media-icon-color: #ffffff;
  
  /* 控件背景 */
  --media-control-background: rgba(20, 20, 30, 0.7);
  --media-control-hover-background: rgba(50, 50, 60, 0.9);
  
  /* 控件尺寸 */
  --media-control-height: 48px;
  --media-button-icon-width: 24px;
  --media-button-icon-height: 24px;
}
```

### 预设主题

#### 暗色主题
```css
/* 暗色主题 */
media-controller.dark-theme {
  --media-primary-color: #00d4ff;
  --media-secondary-color: #ffffff;
  --media-text-color: #ffffff;
  --media-icon-color: #ffffff;
  
  --media-control-background: rgba(0, 0, 0, 0.8);
  --media-control-hover-background: rgba(0, 212, 255, 0.2);
  
  --media-time-range-buffered-color: rgba(255, 255, 255, 0.3);
  --media-range-track-background: rgba(255, 255, 255, 0.2);
}

body.dark {
  background: #1a1a1a;
}
```

#### 亮色主题
```css
/* 亮色主题 */
media-controller.light-theme {
  --media-primary-color: #0078ff;
  --media-secondary-color: #000000;
  --media-text-color: #000000;
  --media-icon-color: #000000;
  
  --media-control-background: rgba(255, 255, 255, 0.9);
  --media-control-hover-background: rgba(0, 120, 255, 0.1);
  
  --media-time-range-buffered-color: rgba(0, 0, 0, 0.2);
  --media-range-track-background: rgba(0, 0, 0, 0.1);
}
```

#### 品牌主题
```css
/* 自定义品牌主题 */
media-controller.brand-theme {
  --media-primary-color: #ff6b6b;
  --media-text-color: #ffffff;
  --media-icon-color: #ffffff;
  
  --media-control-background: rgba(45, 45, 45, 0.9);
  --media-control-hover-background: rgba(255, 107, 107, 0.2);
  
  --media-button-icon-width: 28px;
  --media-button-icon-height: 28px;
  --media-control-height: 52px;
  
  --media-font-family: 'Inter', -apple-system, sans-serif;
  --media-font-size: 15px;
  --media-font-weight: 600;
}
```

---

## 响应式主题

### 基于屏幕尺寸的主题

```css
/* 大屏幕主题 */
@media (min-width: 1024px) {
  media-controller {
    --media-control-height: 56px;
    --media-button-icon-width: 32px;
    --media-button-icon-height: 32px;
    --media-font-size: 16px;
  }
}

/* 中等屏幕主题 */
@media (max-width: 1023px) and (min-width: 768px) {
  media-controller {
    --media-control-height: 48px;
    --media-button-icon-width: 24px;
    --media-button-icon-height: 24px;
  }
}

/* 小屏幕主题 */
@media (max-width: 767px) {
  media-controller {
    --media-control-height: 40px;
    --media-button-icon-width: 20px;
    --media-button-icon-height: 20px;
    --media-font-size: 12px;
  }
}
```

### 基于用户偏好的主题

```css
/* 自动适配系统主题 */
@media (prefers-color-scheme: dark) {
  media-controller {
    --media-primary-color: #00d4ff;
    --media-control-background: rgba(0, 0, 0, 0.8);
  }
}

@media (prefers-color-scheme: light) {
  media-controller {
    --media-primary-color: #0078ff;
    --media-control-background: rgba(255, 255, 255, 0.9);
  }
}
```

---

## 主题组件

### 创建自定义主题组件

```html
<!-- 自定义主题组件 -->
<template id="my-theme-template">
  <style>
    :host {
      /* 主题变量 */
      --my-brand-color: #ff6b6b;
      --my-bg-color: rgba(45, 45, 45, 0.95);
    }
    
    media-controller {
      --media-primary-color: var(--my-brand-color);
      --media-control-background: var(--my-bg-color);
    }
  </style>
  
  <slot></slot>
</template>

<my-theme>
  <media-controller>
    <video slot="media" src="video.mp4"></video>
    <!-- 控件 -->
  </media-controller>
</my-theme>

<script>
  class MyTheme extends HTMLElement {
    constructor() {
      super();
      const template = document.getElementById('my-theme-template');
      const shadowRoot = this.attachShadow({ mode: 'open' });
      shadowRoot.appendChild(template.content.cloneNode(true));
    }
  }
  
  customElements.define('my-theme', MyTheme);
</script>
```

### 使用 media-theme-element

Media Chrome 提供了 `media-theme-element` 基类用于创建主题。

```javascript
import { MediaThemeElement } from 'media-chrome';

class MyCustomTheme extends MediaThemeElement {
  constructor() {
    super();
    
    // 定义主题模板
    this.template = () => {
      return `
        <style>
          :host {
            --theme-primary: #ff6b6b;
          }
          
          media-controller {
            --media-primary-color: var(--theme-primary);
          }
        </style>
        
        <slot></slot>
      `;
    };
  }
}

customElements.define('my-custom-theme', MyCustomTheme);
```

**使用：**
```html
<my-custom-theme>
  <media-controller>
    <video slot="media" src="video.mp4"></video>
    <!-- 控件 -->
  </media-controller>
</my-custom-theme>
```

---

## 高级主题定制

### 动态主题切换

```html
<media-controller id="player" class="dark-theme">
  <video slot="media" src="video.mp4"></video>
  <!-- 控件 -->
</media-controller>

<button id="toggle-theme">切换主题</button>

<script>
  const player = document.getElementById('player');
  const toggleBtn = document.getElementById('toggle-theme');
  let isDark = true;
  
  toggleBtn.addEventListener('click', () => {
    isDark = !isDark;
    player.className = isDark ? 'dark-theme' : 'light-theme';
  });
</script>
```

### 主题变量继承

```css
/* 在父元素定义变量 */
.player-container {
  --brand-color: #ff6b6b;
  --brand-bg: rgba(45, 45, 45, 0.9);
}

/* 在播放器中继承 */
media-controller {
  --media-primary-color: var(--brand-color);
  --media-control-background: var(--brand-bg);
}
```

### 不同状态的样式

```css
/* 播放状态 */
media-controller:not([mediapaused]) {
  /* 播放中的样式 */
}

/* 暂停状态 */
media-controller[mediapaused] {
  /* 暂停时的样式 */
}

/* 全屏状态 */
media-controller[mediaisfullscreen] {
  /* 全屏时的样式 */
  --media-control-height: 64px;
}

/* 加载状态 */
media-controller[medialoading] {
  /* 加载中的样式 */
}
```

---

## 主题共享

### 导出主题

```css
/* themes/dark.css */
:root {
  --theme-dark-primary: #00d4ff;
  --theme-dark-bg: rgba(0, 0, 0, 0.8);
}

media-controller.dark {
  --media-primary-color: var(--theme-dark-primary);
  --media-control-background: var(--theme-dark-bg);
}
```

```css
/* themes/light.css */
:root {
  --theme-light-primary: #0078ff;
  --theme-light-bg: rgba(255, 255, 255, 0.9);
}

media-controller.light {
  --media-primary-color: var(--theme-light-primary);
  --media-control-background: var(--theme-light-bg);
}
```

### 引入主题

```html
<!-- 引入主题文件 -->
<link rel="stylesheet" href="themes/dark.css">

<!-- 应用主题 -->
<media-controller class="dark">
  <!-- 播放器内容 -->
</media-controller>
```

---

## 主题最佳实践

### 1. 语义化变量命名

```css
/* ✅ 好的命名 */
media-controller {
  --player-brand-color: #ff6b6b;
  --player-text-color: #ffffff;
  --player-bg-color: rgba(0, 0, 0, 0.8);
}

/* ❌ 不好的命名 */
media-controller {
  --color1: #ff6b6b;
  --color2: #ffffff;
}
```

### 2. 分离关注点

```css
/* 颜色主题 */
media-controller {
  --theme-primary: #ff6b6b;
  --theme-secondary: #ffffff;
  --theme-background: rgba(0, 0, 0, 0.8);
}

/* 布局主题 */
media-controller {
  --layout-control-height: 48px;
  --layout-icon-size: 24px;
  --layout-spacing: 10px;
}

/* 字体主题 */
media-controller {
  --font-family: 'Inter', sans-serif;
  --font-size: 14px;
  --font-weight: 500;
}
```

### 3. 提供默认值

```css
/* 提供默认值，方便覆盖 */
media-controller {
  --media-primary-color: var(--theme-primary, #0078ff);
  --media-control-background: var(--theme-background, rgba(20, 20, 30, 0.7));
}
```

### 4. 使用 CSS 变量作用域

```css
/* 全局主题变量 */
:root {
  --global-brand-color: #ff6b6b;
}

/* 播放器特定变量 */
media-controller {
  --media-primary-color: var(--global-brand-color);
}

/* 单个播放器实例变量 */
#special-player {
  --media-primary-color: #00ff00;
}
```

---

## 主题示例

### Netflix 风格主题

```css
media-controller.netflix-theme {
  --media-primary-color: #e50914;
  --media-text-color: #ffffff;
  --media-icon-color: #ffffff;
  
  --media-control-background: linear-gradient(
    to top,
    rgba(20, 20, 20, 0.95) 0%,
    rgba(20, 20, 20, 0) 100%
  );
  --media-control-hover-background: rgba(229, 9, 20, 0.2);
  
  --media-control-height: 60px;
  --media-button-icon-width: 32px;
  --media-button-icon-height: 32px;
  
  --media-font-family: 'Helvetica Neue', Arial, sans-serif;
  --media-font-size: 16px;
  --media-font-weight: 600;
  
  --media-range-track-height: 4px;
  --media-range-thumb-height: 16px;
  --media-range-thumb-width: 16px;
}
```

### YouTube 风格主题

```css
media-controller.youtube-theme {
  --media-primary-color: #ff0000;
  --media-text-color: #ffffff;
  --media-icon-color: #ffffff;
  
  --media-control-background: rgba(0, 0, 0, 0.8);
  --media-control-hover-background: rgba(255, 0, 0, 0.1);
  
  --media-control-height: 48px;
  --media-button-icon-width: 24px;
  --media-button-icon-height: 24px;
  
  --media-font-family: 'Roboto', Arial, sans-serif;
  --media-font-size: 13px;
  --media-font-weight: 500;
  
  --media-time-range-buffered-color: rgba(255, 255, 255, 0.4);
  --media-range-track-height: 3px;
}
```

### Spotify 风格主题（音频播放器）

```css
media-controller.spotify-theme {
  --media-primary-color: #1db954;
  --media-text-color: #ffffff;
  --media-icon-color: #ffffff;
  
  --media-control-background: #282828;
  --media-control-hover-background: rgba(29, 185, 84, 0.2);
  
  --media-control-height: 56px;
  --media-button-icon-width: 28px;
  --media-button-icon-height: 28px;
  
  --media-font-family: 'Circular', -apple-system, sans-serif;
  --media-font-size: 14px;
  --media-font-weight: 500;
  
  --media-range-track-height: 4px;
  --media-range-thumb-height: 12px;
  --media-range-thumb-width: 12px;
}
```

---

## 参考资源

- 完整 CSS 变量列表：`references/css-variables.md`
- 组件清单：`references/components-catalog.md`
- 在线示例：https://media-chrome.mux.dev/examples/vanilla/
