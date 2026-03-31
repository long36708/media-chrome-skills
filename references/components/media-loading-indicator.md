# Media Loading Indicator

## 组件概述

加载指示器组件，在媒体缓冲时自动显示。默认隐藏，仅在媒体加载卡顿时出现。

## 属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `loadingdelay` | number | 300 | 加载指示器延迟显示的毫秒数 |

## Slots

| Slot | 说明 |
|------|------|
| `icon` | 自定义加载图标 |

## 状态属性

| 属性 | 说明 |
|------|------|
| `medialoading` | 是否正在加载 |

## CSS 变量

| 变量 | 说明 |
|------|------|
| `--media-loading-indicator-opacity` | 控制不透明度（设为 1 强制可见） |
| `--media-loading-indicator-transition-delay` | 过渡延迟（等同于 loadingdelay） |

## 基础用法

```html
<media-controller>
  <video slot="media" src="video.mp4" playsinline muted></video>
  <media-loading-indicator slot="centered-chrome"></media-loading-indicator>
</media-controller>
```

## 最佳实践

### 1. 配置延迟显示

避免短暂加载时闪烁：
```html
<!-- 延迟 1 秒后显示 -->
<media-loading-indicator loadingdelay="1000"></media-loading-indicator>

<!-- CSS 方式 -->
<style>
  media-loading-indicator {
    --media-loading-indicator-transition-delay: 1000ms;
  }
</style>

<!-- JS 方式 -->
<script>
  const indicator = document.querySelector('media-loading-indicator');
  indicator.loadingDelay = 1000;
</script>
```

### 2. 自定义加载图标

```html
<media-loading-indicator slot="centered-chrome">
  <svg slot="icon" viewBox="-12 -15 48 60" width="48" height="60">
    <path d="M0 0h4v10H0z">
      <animateTransform attributeType="xml" attributeName="transform"
        type="translate" values="0 0; 0 20; 0 0" begin="0" dur="0.6s" repeatCount="indefinite"/>
    </path>
    <path d="M10 0h4v10h-4z">
      <animateTransform attributeType="xml" attributeName="transform"
        type="translate" values="0 0; 0 20; 0 0" begin="0.2s" dur="0.6s" repeatCount="indefinite"/>
    </path>
    <path d="M20 0h4v10h-4z">
      <animateTransform attributeType="xml" attributeName="transform"
        type="translate" values="0 0; 0 20; 0 0" begin="0.4s" dur="0.6s" repeatCount="indefinite"/>
    </path>
  </svg>
</media-loading-indicator>
```

### 3. 自定义旋转加载动画

```css
media-loading-indicator {
  --media-loading-indicator-opacity: 1;
}

media-loading-indicator::before {
  content: '';
  display: block;
  width: 40px;
  height: 40px;
  border: 3px solid rgba(255, 255, 255, 0.2);
  border-top-color: white;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
```

### 4. 加载时半透明

```css
media-loading-indicator[medialoading]:not([mediapaused]) {
  --media-loading-indicator-opacity: 0.75;
}
```

## 踩坑经验

### 坑1：加载指示器一直不显示

**问题**：网络卡顿时看不到加载指示器。

**原因**：组件默认放在 `centered-chrome` slot，如果该 slot 有其他元素可能被遮挡。

**解决方案**：
```html
<!-- 确保放在 centered-chrome slot -->
<media-loading-indicator slot="centered-chrome"></media-loading-indicator>
```

### 坑2：加载指示器闪烁

**问题**：短暂缓冲时加载指示器一闪而过。

**解决方案**：增加延迟：
```html
<media-loading-indicator loadingdelay="1000"></media-loading-indicator>
```

### 坑3：调试时看不到加载指示器

**问题**：开发时想预览加载指示器的样式。

**解决方案**：强制可见：
```css
media-loading-indicator {
  --media-loading-indicator-opacity: 1;
}
```