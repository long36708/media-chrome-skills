# Media Chrome 组件清单

## 容器组件

### media-controller

**核心控制器** - 管理所有媒体状态和事件分发

**属性：**
- `audio` - 标记为音频播放器
- `defaultsubtitles` - 默认开启字幕
- `hotkeys` - 热键配置（如 `nospace noarrowleft`）
- `keyboardforwardseekoffset` - 快进偏移量（秒）
- `keyboardbackwardseekoffset` - 快退偏移量（秒）
- `nohotkeys` - 禁用所有热键
- `novolumepref` - 不保存音量偏好
- `storage` - 自定义存储键名

**Slots:**
- `media` - 媒体元素（video/audio/其他）
- `poster` - 封面图片
- `centered-chrome` - 居中控件（如加载指示器）
- `top-chrome` - 上方控件区域
- `bottom-chrome` - 下方控件区域（默认）

**状态属性（只读）：**
- `mediapaused` - 是否暂停
- `mediamuted` - 是否静音
- `mediavolume` - 音量值（0-1）
- `mediatime` - 当前时间
- `mediaduration` - 总时长
- `mediabuffered` - 缓冲进度
- `mediaplaybackrate` - 播放速率
- `mediaisfullscreen` - 是否全屏

### media-control-bar

**控制条容器** - 水平排列控制组件

**属性：**
- 无特殊属性

**Slots:**
- 默认 slot - 接受任意控制组件

---

## 按钮类组件

### media-play-button

**播放/暂停按钮**

**属性：**
- 无特殊属性

**状态属性（只读）：**
- `mediapaused` - 暂停状态

### media-mute-button

**静音按钮**

**属性：**
- 无特殊属性

**状态属性（只读）：**
- `mediamuted` - 静音状态
- `mediavolume` - 音量值

### media-fullscreen-button

**全屏按钮**

**属性：**
- 无特殊属性

**状态属性（只读）：**
- `mediaisfullscreen` - 全屏状态

### media-pip-button

**画中画按钮**

**属性：**
- 无特殊属性

**状态属性（只读）：**
- `mediaispip` - 画中画状态
- `mediapipunavailable` - 画中画不可用

### media-airplay-button

**AirPlay 投屏按钮**

**状态属性（只读）：**
- `mediaairplayunavailable` - AirPlay 不可用

### media-cast-button

**Chromecast 投屏按钮**

**状态属性（只读）：**
- `mediacastunavailable` - Cast 不可用

### media-captions-button

**字幕按钮**

**状态属性（只读）：**
- `mediasubtitleslist` - 字幕列表
- `mediasubtitlesshowing` - 当前显示的字幕

### media-loop-button

**循环播放按钮**

**状态属性（只读）：**
- `medialooped` - 循环状态

### media-playback-rate-button

**播放速率按钮**

**属性：**
- `rates` - 速率选项（如 `0.5 0.75 1 1.25 1.5 2`）

**状态属性（只读）：**
- `mediaplaybackrate` - 当前速率

### media-seek-forward-button

**快进按钮**

**属性：**
- `seekoffset` - 快进秒数（默认 30）

### media-seek-backward-button

**快退按钮**

**属性：**
- `seekoffset` - 快退秒数（默认 10）

### media-live-button

**直播指示器/按钮**

**状态属性（只读）：**
- `medialivestate` - 直播状态

---

## 显示类组件

### media-time-display

**当前时间显示**

**属性：**
- `showduration` - 显示总时长
- `remaining` - 显示剩余时间
- `toggle` - 点击切换显示模式

**状态属性（只读）：**
- `mediatime` - 当前时间
- `mediaduration` - 总时长

### media-duration-display

**总时长显示**

**状态属性（只读）：**
- `mediaduration` - 总时长

### media-poster-image

**封面图片**

**属性：**
- `src` - 图片 URL
- 无其他特殊属性

**Slots:**
- `poster` - 必须使用此 slot

### media-loading-indicator

**加载指示器**

**属性：**
- `noautohide` - 不自动隐藏

### media-preview-thumbnail

**预览缩略图**

**Slots:**
- `preview` - 在 time-range 中使用

### media-preview-time-display

**预览时间显示**

**Slots:**
- `preview` - 在 time-range 中使用

### media-preview-chapter-display

**章节预览显示**

**Slots:**
- `preview` - 在 time-range 中使用

### media-text-display

**文本显示组件**

**Slots:**
- 默认 slot - 显示文本内容

---

## 滑块类组件

### media-time-range

**时间轴进度条**

**属性：**
- 无特殊属性

**Slots:**
- `preview` - 预览元素（thumbnail, time-display, chapter-display）

**状态属性（只读）：**
- `mediatime` - 当前时间
- `mediaduration` - 总时长
- `mediabuffered` - 缓冲进度

**CSS 变量：**
- `--media-time-range-buffered-color` - 缓冲颜色
- `--media-time-range-progress-color` - 进度颜色
- `--media-range-track-background` - 轨道背景

### media-volume-range

**音量滑块**

**属性：**
- 无特殊属性

**状态属性（只读）：**
- `mediavolume` - 音量值
- `mediamuted` - 静音状态

---

## 菜单类组件

### media-settings-menu

**设置菜单**

**属性：**
- `hidden` - 默认隐藏
- `anchor` - 锚点位置（`auto`, `top`, `bottom`）

**Slots:**
- 默认 slot - `media-settings-menu-item` 元素

### media-settings-menu-item

**设置菜单项**

**Slots:**
- `submenu` - 子菜单（如 `media-playback-rate-menu`）

### media-captions-menu

**字幕选择菜单**

**状态属性（只读）：**
- `mediasubtitleslist` - 字幕列表
- `mediasubtitlesshowing` - 当前字幕

### media-rendition-menu

**画质选择菜单**

**状态属性（只读）：**
- `mediarenditionlist` - 画质列表
- `mediarenditionselected` - 当前画质

### media-audio-track-menu

**音轨选择菜单**

**状态属性（只读）：**
- `mediaaudiotracklist` - 音轨列表
- `mediaaudiotrackselected` - 当前音轨

### media-playback-rate-menu

**播放速率菜单**

**状态属性（只读）：**
- `mediaplaybackrate` - 当前速率

### media-settings-menu-button

**设置菜单按钮**

**Slots:**
- 默认 slot - `media-settings-menu` 元素

---

## 对话框类组件

### media-chrome-dialog

**对话框基类**

**属性：**
- `open` - 打开状态

### media-error-dialog

**错误对话框**

**Slots:**
- 默认 slot - 错误消息内容

### media-keyboard-shortcuts-dialog

**键盘快捷键对话框**

---

## 工具类组件

### media-tooltip

**工具提示组件**

**属性：**
- `placement` - 位置（`top`, `bottom`, `left`, `right`）

### media-gesture-receiver

**手势接收器**

**属性：**
- `gesture` - 手势类型

### media-theme-element

**主题元素基类**

**Slots:**
- 默认 slot - `media-controller` 元素

---

## 组件组合模式

### 最小视频播放器
```html
<media-controller>
  <video slot="media" src="video.mp4"></video>
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-mute-button></media-mute-button>
    <media-time-range></media-time-range>
    <media-fullscreen-button></media-fullscreen-button>
  </media-control-bar>
</media-controller>
```

### 完整功能播放器
```html
<media-controller defaultsubtitles>
  <video slot="media" src="video.mp4">
    <track kind="captions" src="captions.vtt">
    <track kind="metadata" label="thumbnails" src="thumbnails.vtt">
  </video>
  
  <media-poster-image slot="poster" src="poster.jpg"></media-poster-image>
  <media-loading-indicator slot="centered-chrome"></media-loading-indicator>
  
  <media-control-bar slot="top-chrome">
    <media-captions-button></media-captions-button>
  </media-control-bar>
  
  <media-control-bar>
    <media-seek-backward-button></media-seek-backward-button>
    <media-play-button></media-play-button>
    <media-seek-forward-button></media-seek-forward-button>
    <media-mute-button></media-mute-button>
    <media-volume-range></media-volume-range>
    <media-time-display showduration></media-time-display>
    <media-time-range>
      <media-preview-thumbnail slot="preview"></media-preview-thumbnail>
      <media-preview-time-display slot="preview"></media-preview-time-display>
    </media-time-range>
    <media-pip-button></media-pip-button>
    <media-fullscreen-button></media-fullscreen-button>
    <media-settings-menu-button>
      <media-settings-menu hidden>
        <media-settings-menu-item>
          Speed
          <media-playback-rate-menu slot="submenu" hidden></media-playback-rate-menu>
        </media-settings-menu-item>
        <media-settings-menu-item>
          Quality
          <media-rendition-menu slot="submenu" hidden></media-rendition-menu>
        </media-settings-menu-item>
      </media-settings-menu>
    </media-settings-menu-button>
  </media-control-bar>
</media-controller>
```
