# Media Settings Menu

## 组件概述

设置菜单组件，用于嵌套子菜单项（如画质、速度、字幕设置）。需要额外导入菜单模块。

> 需要额外导入菜单模块：
> ```js
> import "media-chrome";
> import "media-chrome/menu";
> ```

## 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `hidden` | boolean | 默认隐藏 |
| `anchor` | string | 锚点位置：`auto`、`top`、`bottom` |

## 基础用法

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted></video>
  
  <media-settings-menu hidden anchor="auto">
    <media-settings-menu-item>
      Speed
      <media-playback-rate-menu slot="submenu" hidden>
        <div slot="title">Speed</div>
      </media-playback-rate-menu>
    </media-settings-menu-item>
    <media-settings-menu-item>
      Quality
      <media-rendition-menu slot="submenu" hidden>
        <div slot="title">Quality</div>
      </media-rendition-menu>
    </media-settings-menu-item>
    <media-settings-menu-item>
      Captions
      <media-captions-menu slot="submenu" hidden>
        <div slot="title">Captions</div>
      </media-captions-menu>
    </media-settings-menu-item>
  </media-settings-menu>
  
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-time-range></media-time-range>
    <media-settings-menu-button></media-settings-menu-button>
  </media-control-bar>
</media-controller>
```

## 最佳实践

### 1. 配合 settings-menu-button 使用

```html
<media-settings-menu-button>
  <media-settings-menu hidden>
    <media-settings-menu-item>
      Speed
      <media-playback-rate-menu slot="submenu" hidden></media-playback-rate-menu>
    </media-settings-menu-item>
  </media-settings-menu>
</media-settings-menu-button>
```

### 2. 使用 anchor 控制弹出方向

```html
<!-- 自动选择方向 -->
<media-settings-menu hidden anchor="auto">

<!-- 向上弹出 -->
<media-settings-menu hidden anchor="top">
```

## 踩坑经验

### 坑1：菜单组件不显示

**问题**：导入 `media-chrome` 后，settings-menu 不工作。

**原因**：菜单组件在单独的模块中。

**解决方案**：
```js
import "media-chrome";
import "media-chrome/menu";
```

### 坑2：菜单没有隐藏属性导致页面闪烁

**问题**：页面加载时菜单短暂可见。

**解决方案**：始终设置 `hidden` 属性：
```html
<media-settings-menu hidden>...</media-settings-menu>
```