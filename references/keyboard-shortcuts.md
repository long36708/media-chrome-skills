# 键盘快捷键

Media Chrome 内置键盘快捷键支持，用户可以通过键盘控制播放器。

---

## 默认快捷键

| 按键 | 功能 | 禁用名称 |
|------|------|----------|
| `Space` | 播放/暂停 | `nospace` |
| `K` | 播放/暂停 | `nok` |
| `M` | 静音/取消静音 | `nom` |
| `F` | 全屏切换 | `nof` |
| `C` | 字幕切换 | `noc` |
| `P` | 画中画切换 | `nop` |
| `←` | 快退 10 秒 | `noarrowleft` |
| `J` | 快退 10 秒 | `noj` |
| `→` | 快进 10 秒 | `noarrowright` |
| `L` | 快进 10 秒 | `nol` |
| `↑` | 音量增加 | `noarrowup` |
| `↓` | 音量减少 | `noarrowdown` |
| `<` | 降低播放速率 | `no<` 或 `no&lt;` |
| `>` | 增加播放速率 | `no>` 或 `no&gt;` |
| `Shift + /` | 显示快捷键帮助 | `noshift+/` |

---

## 禁用快捷键

### 禁用所有快捷键

```html
<media-controller nohotkeys>
  <video slot="media" src="video.mp4"></video>
</media-controller>
```

### 禁用特定快捷键

```html
<!-- 禁用空格键和左右箭头 -->
<media-controller hotkeys="nospace noarrowleft noarrowright">
  <video slot="media" src="video.mp4"></video>
</media-controller>

<!-- 禁用快进/快退 -->
<media-controller hotkeys="noarrowleft noarrowright noj nol">
  <video slot="media" src="video.mp4"></video>
</media-controller>
```

### JavaScript 动态控制

```javascript
const controller = document.querySelector('media-controller');

// 添加禁用
controller.hotkeys.add('noarrowleft', 'noarrowright');

// 移除禁用
controller.hotkeys.remove('noarrowleft', 'noarrowright');

// 切换
controller.hotkeys.toggle('nospace');
```

---

## 自定义快捷键偏移

### 自定义快进/快退秒数

```html
<media-controller
  keyboardforwardseekoffset="15"
  keyboardbackwardseekoffset="5">
  <video slot="media" src="video.mp4"></video>
</media-controller>
```

---

## 自定义交互元素

如果某个元素需要使用特定按键，可以通过 `keysused` 属性阻止快捷键触发：

### 属性方式

```html
<media-time-range keysused="ArrowLeft ArrowRight Space"></media-time-range>
```

### JavaScript 属性

```javascript
class MyInteractiveElement extends HTMLElement {
  get keysUsed() {
    return ['Enter', ' '];
  }
}
```

### 事件处理中阻止

```javascript
element.addEventListener('keydown', (e) => {
  if (e.key === ' ') {
    e.stopPropagation(); // 阻止冒泡到 media-controller
    // 自定义处理
  }
});
```

---

## 快捷键帮助对话框

### 显示帮助

用户按 `Shift + /` (即 `?`) 时，会显示快捷键帮助对话框。

### 自定义帮助对话框

```html
<media-keyboard-shortcuts-dialog>
  <div>
    <h3>键盘快捷键</h3>
    <ul>
      <li>Space - 播放/暂停</li>
      <li>M - 静音</li>
      <li>F - 全屏</li>
    </ul>
  </div>
</media-keyboard-shortcuts-dialog>
```

---

## 焦点管理

### 焦点在播放器内

当焦点在 `<media-controller>` 内部时，快捷键生效：

```javascript
// 检查焦点是否在播放器内
const controller = document.querySelector('media-controller');
const isFocused = controller.contains(document.activeElement);
```

### 自动聚焦

```html
<media-controller tabindex="0">
  <video slot="media" src="video.mp4"></video>
</media-controller>
```

---

## 直播流快捷键

对于直播流，可能需要禁用快进/快退：

```html
<media-controller 
  defaultstreamtype="live"
  hotkeys="noarrowleft noarrowright noj nol">
  <hls-video slot="media" src="live.m3u8"></hls-video>
</media-controller>
```

---

## 完整示例

```html
<media-controller
  keyboardforwardseekoffset="15"
  keyboardbackwardseekoffset="5"
  hotkeys="no< no>">
  <video slot="media" src="video.mp4" playsinline></video>
  
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-mute-button></media-mute-button>
    <media-time-range></media-time-range>
    <media-fullscreen-button></media-fullscreen-button>
  </media-control-bar>
</media-controller>

<script>
const controller = document.querySelector('media-controller');

// 监听快捷键事件
controller.addEventListener('keydown', (e) => {
  console.log('Key pressed:', e.key);
});

// 动态控制快捷键
function disableSeekingForLive() {
  controller.hotkeys.add('noarrowleft', 'noarrowright', 'noj', 'nol');
}

function enableSeekingForVod() {
  controller.hotkeys.remove('noarrowleft', 'noarrowright', 'noj', 'nol');
}
</script>
```

---

## 可访问性考虑

### 焦点指示

```css
media-controller:focus {
  outline: 2px solid var(--media-primary-color);
  outline-offset: 2px;
}

media-controller *:focus {
  outline: 2px solid var(--media-primary-color);
  outline-offset: 2px;
}
```

### 跳过链接

```html
<a href="#skip-player" class="skip-link">跳过播放器</a>

<media-controller>
  <video slot="media" src="video.mp4"></video>
</media-controller>

<div id="skip-player">播放器后的内容</div>
```

### 屏幕阅读器

快捷键操作会通过 ARIA 属性传达给屏幕阅读器：

```html
<media-play-button aria-label="播放"></media-play-button>
```
