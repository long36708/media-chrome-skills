# Media Playback Rate Button

## 组件概述

播放速率按钮，点击循环切换播放速度。按从慢到快的顺序循环。

## 属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `rates` | string | `0.5 0.75 1 1.25 1.5 2` | 可选速率列表（空格分隔） |

## 状态属性

| 属性 | 说明 |
|------|------|
| `mediaplaybackrate` | 当前播放速率 |

## 基础用法

```html
<media-playback-rate-button></media-playback-rate-button>

<!-- 自定义速率列表 -->
<media-playback-rate-button rates="0.5 1 1.5 2"></media-playback-rate-button>
```

## 最佳实践

### 1. 根据速率改变颜色

```css
/* 暂停(0x) */
media-playback-rate-button[mediaplaybackrate="0"] {
  --media-primary-color: red;
}

/* 慢速(0.x) */
media-playback-rate-button[mediaplaybackrate^="0."] {
  --media-primary-color: yellow;
}

/* 正常或快速(1.x, 2.x) */
media-playback-rate-button:is([mediaplaybackrate^="2"], [mediaplaybackrate^="1."]) {
  --media-primary-color: green;
}
```

### 2. 简化速率选项

```html
<!-- 仅提供常用速率 -->
<media-playback-rate-button rates="0.5 1 1.5 2"></media-playback-rate-button>
```

## 踩坑经验

### 坑1：速率列表的顺序不影响循环顺序

**问题**：设置 `rates="2 1 0.5"` 但点击后仍然是 0.5 → 1 → 2 的顺序。

**原因**：Media Chrome 内部会自动按从小到大排序后循环。

### 坑2：某些浏览器不支持非标准速率

**问题**：设置 `0.75` 或 `1.25` 速率后实际没有变化。

**原因**：部分浏览器只支持 0.5、1、1.5、2 等常见值。

**解决方案**：优先使用常见速率值。