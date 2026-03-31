# 国际化（i18n）

Media Chrome 支持多语言 UI，可以轻松切换播放器语言。

---

## 支持的语言

- **English (en)** - 默认语言，内置在主包中
- **Spanish (es)**
- **French (fr)**
- **Portuguese (pt)**

---

## 引入语言包

### CDN 方式

```html
<!-- 主包 -->
<script type="module" src="https://cdn.jsdelivr.net/npm/media-chrome@4"></script>

<!-- 语言包 -->
<script type="module" src="https://cdn.jsdelivr.net/npm/media-chrome@4/dist/lang/es.js"></script>
```

> 注意：语言包只能与 `media-chrome@4` 配合使用，不能使用 `+esm` 版本。

### NPM 方式

```javascript
import 'media-chrome';
import 'media-chrome/lang/pt.js';
```

---

## 设置语言

### 通过 HTML 属性

```html
<media-controller lang="fr">
  <video slot="media" src="video.mp4"></video>
</media-controller>
```

### 通过 JavaScript

```javascript
const controller = document.querySelector('media-controller');
controller.lang = 'es';
```

### 通过浏览器设置

Media Chrome 自动检测浏览器语言设置：

```javascript
// 浏览器语言
const browserLang = navigator.language; // 如 'zh-CN', 'en-US'

// Media Chrome 会尝试匹配
// 如果没有对应语言包，回退到英语
```

---

## 添加新语言

### 创建语言文件

```javascript
// lang/zh.js
import { i18n } from 'media-chrome';

i18n.zh = {
  // 播放/暂停
  'Play': '播放',
  'Pause': '暂停',
  
  // 静音
  'Mute': '静音',
  'Unmute': '取消静音',
  
  // 全屏
  'Enter Fullscreen': '进入全屏',
  'Exit Fullscreen': '退出全屏',
  
  // 画中画
  'Enter Picture-in-Picture': '进入画中画',
  'Exit Picture-in-Picture': '退出画中画',
  
  // 字幕
  'Captions': '字幕',
  'Subtitles': '字幕',
  'Off': '关闭',
  
  // 播放速率
  'Playback Rate': '播放速率',
  'Normal': '正常',
  
  // 时间
  'Current time': '当前时间',
  'Duration': '时长',
  
  // 直播
  'LIVE': '直播',
  
  // 设置
  'Settings': '设置',
  'Quality': '画质',
  'Audio': '音频',
  
  // AirPlay
  'AirPlay': 'AirPlay',
  
  // Cast
  'Cast': '投屏',
  
  // 错误
  'An error has occurred': '发生错误',
  'Video cannot be played': '无法播放视频',
};
```

### 引入自定义语言

```javascript
import 'media-chrome';
import './lang/zh.js';

// 设置语言
document.querySelector('media-controller').lang = 'zh';
```

---

## 自定义标签文本

### 通过 slot 自定义

```html
<media-play-button>
  <span slot="play">播放</span>
  <span slot="pause">暂停</span>
</media-play-button>

<media-mute-button>
  <span slot="high">高音量</span>
  <span slot="medium">中音量</span>
  <span slot="low">低音量</span>
  <span slot="off">静音</span>
</media-mute-button>
```

### ARIA 标签

```html
<media-play-button aria-label="播放视频"></media-play-button>
<media-mute-button aria-label="切换静音"></media-mute-button>
<media-fullscreen-button aria-label="切换全屏"></media-fullscreen-button>
```

---

## RTL 支持

Media Chrome 支持 RTL（从右到左）布局：

```html
<media-controller dir="rtl" lang="ar">
  <video slot="media" src="video.mp4"></video>
</media-controller>
```

---

## 完整多语言示例

```html
<!DOCTYPE html>
<html lang="zh">
<head>
  <meta charset="UTF-8">
  <title>多语言播放器</title>
</head>
<body>
  <script type="module">
    import 'media-chrome';
    // 自定义中文语言包
    import { i18n } from 'media-chrome';
    
    i18n.zh = {
      'Play': '播放',
      'Pause': '暂停',
      'Mute': '静音',
      'Unmute': '取消静音',
      'Enter Fullscreen': '进入全屏',
      'Exit Fullscreen': '退出全屏',
    };
  </script>
  
  <media-controller lang="zh">
    <video slot="media" src="video.mp4"></video>
    <media-control-bar>
      <media-play-button></media-play-button>
      <media-mute-button></media-mute-button>
      <media-time-range></media-time-range>
      <media-fullscreen-button></media-fullscreen-button>
    </media-control-bar>
  </media-controller>
  
  <script>
    // 语言切换
    function setLanguage(lang) {
      document.querySelector('media-controller').lang = lang;
    }
  </script>
</body>
</html>
```

---

## 语言切换 UI

```html
<media-controller id="player" lang="en">
  <video slot="media" src="video.mp4"></video>
</media-controller>

<select onchange="changeLanguage(this.value)">
  <option value="en">English</option>
  <option value="es">Español</option>
  <option value="fr">Français</option>
  <option value="pt">Português</option>
</select>

<script>
function changeLanguage(lang) {
  document.getElementById('player').lang = lang;
}
</script>
```

---

## 注意事项

1. **语言包顺序**：必须先加载 `media-chrome` 主包，再加载语言包

2. **回退机制**：如果请求的语言不可用，会回退到英语

3. **自定义优先**：通过 slot 自定义的文本优先于语言包

4. **缓存**：语言设置不会被持久化，需要手动管理
