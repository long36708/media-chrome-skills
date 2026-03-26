# 支持的媒体元素

Media Chrome 支持多种媒体源，通过引入相应的媒体元素扩展，可以使用统一的控制界面。

## HTML5 原生媒体

### Video 元素
```html
<media-controller>
  <video slot="media" src="video.mp4" crossorigin playsinline>
    <!-- 字幕轨道 -->
    <track kind="captions" label="English" srclang="en" src="captions.vtt">
    <!-- 预览缩略图 -->
    <track kind="metadata" label="thumbnails" src="thumbnails.vtt">
    <!-- 章节 -->
    <track kind="chapters" src="chapters.vtt">
  </video>
  <!-- 控件 -->
</media-controller>
```

**属性：**
- `src` - 视频 URL
- `crossorigin` - 跨域支持
- `playsinline` - iOS 内联播放
- `preload` - 预加载策略（`metadata`, `auto`, `none`）
- `poster` - 封面图片

### Audio 元素
```html
<media-controller audio>
  <audio slot="media" src="audio.mp3"></audio>
  <!-- 控件 -->
</media-controller>
```

---

## HLS (HTTP Live Streaming)

### 引入方式
```html
<script type="module" src="https://cdn.jsdelivr.net/npm/hls-video-element@1.1/+esm"></script>
```

### 使用示例
```html
<media-controller>
  <hls-video
    slot="media"
    src="https://example.com/playlist.m3u8"
    stream-type="on-demand"
    crossorigin
    playsinline>
    
    <!-- 预览缩略图 -->
    <track kind="metadata" label="thumbnails" src="storyboard.vtt">
    <!-- 章节 -->
    <track kind="chapters" src="chapters.vtt">
  </hls-video>
  
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-mute-button></media-mute-button>
    <media-volume-range></media-volume-range>
    <media-time-range></media-time-range>
    <media-fullscreen-button></media-fullscreen-button>
    
    <!-- 设置菜单（包含画质选择） -->
    <media-settings-menu-button>
      <media-settings-menu hidden anchor="auto">
        <media-settings-menu-item>
          Quality
          <media-rendition-menu slot="submenu" hidden></media-rendition-menu>
        </media-settings-menu-item>
      </media-settings-menu>
    </media-settings-menu-button>
  </media-control-bar>
</media-controller>
```

**属性：**
- `src` - M3U8 播放列表 URL
- `stream-type` - 流类型（`on-demand`, `live`）
- `crossorigin` - 跨域支持

**特点：**
- 支持自适应码率
- 支持多音轨
- 支持预览缩略图
- 支持章节标记

---

## DASH (Dynamic Adaptive Streaming over HTTP)

### 引入方式
```html
<script type="module" src="https://cdn.jsdelivr.net/npm/dash-video-element@1.0/+esm"></script>
```

### 使用示例
```html
<media-controller>
  <dash-video
    slot="media"
    src="https://example.com/manifest.mpd"
    crossorigin
    playsinline>
  </dash-video>
  <!-- 控件 -->
</media-controller>
```

**属性：**
- `src` - MPD 清单 URL
- `crossorigin` - 跨域支持

**特点：**
- 支持自适应码率
- 支持多音轨
- 类似 HLS 的功能

---

## YouTube

### 引入方式
```html
<script type="module" src="https://cdn.jsdelivr.net/npm/youtube-video-element@1.0/+esm"></script>
```

### 使用示例
```html
<media-controller>
  <youtube-video
    slot="media"
    src="https://www.youtube.com/watch?v=dQw4w9WgXcQ"
    playsinline>
  </youtube-video>
  
  <media-control-bar>
    <media-play-button></media-play-button>
    <media-mute-button></media-mute-button>
    <media-time-range></media-time-range>
    <media-fullscreen-button></media-fullscreen-button>
  </media-control-bar>
</media-controller>
```

**属性：**
- `src` - YouTube 视频 URL
- `playsinline` - iOS 内联播放

**支持的 URL 格式：**
- `https://www.youtube.com/watch?v=VIDEO_ID`
- `https://youtu.be/VIDEO_ID`
- `https://www.youtube.com/embed/VIDEO_ID`

**特点：**
- 使用统一的 Media Chrome 控件
- 支持播放速率调整
- 支持音量控制

---

## Vimeo

### 引入方式
```html
<script type="module" src="https://cdn.jsdelivr.net/npm/vimeo-video-element@1.0/+esm"></script>
```

### 使用示例
```html
<media-controller>
  <vimeo-video
    slot="media"
    src="https://vimeo.com/123456789"
    playsinline>
  </vimeo-video>
  <!-- 控件 -->
</media-controller>
```

---

## Mux Video

### 引入方式
```html
<script type="module" src="https://cdn.jsdelivr.net/npm/@mux/mux-video@latest/+esm"></script>
```

### 使用示例
```html
<media-controller>
  <mux-video
    slot="media"
    playback-id="DS00Spx1CV902MCtPj5WknGlR102V5HFkDe"
    metadata-video-title="Video Title"
    metadata-viewer-user-id="user-123"
    crossorigin
    playsinline>
    
    <!-- Mux 自动生成的预览缩略图 -->
    <track
      kind="metadata"
      label="thumbnails"
      src="https://image.mux.com/DS00Spx1CV902MCtPj5WknGlR102V5HFkDe/storyboard.vtt">
  </mux-video>
  <!-- 控件 -->
</media-controller>
```

**属性：**
- `playback-id` - Mux 播放 ID
- `metadata-video-title` - 视频标题（用于分析）
- `metadata-viewer-user-id` - 用户 ID（用于分析）

**特点：**
- Mux 平台优化
- 自动生成预览缩略图
- 内置分析功能

---

## Cloudflare Stream

### 引入方式
```html
<script type="module" src="https://cdn.jsdelivr.net/npm/cloudflare-video-element@1.0/+esm"></script>
```

### 使用示例
```html
<media-controller>
  <cloudflare-video
    slot="media"
    src="https://customer-xxxxx.cloudflarestream.com/VIDEO_ID/manifest/video.m3u8"
    playsinline>
  </cloudflare-video>
  <!-- 控件 -->
</media-controller>
```

---

## Video.js

### 引入方式
```html
<script type="module" src="https://cdn.jsdelivr.net/npm/videojs-video-element@1.0/+esm"></script>
```

### 使用示例
```html
<media-controller>
  <videojs-video
    slot="media"
    src="video.mp4"
    playsinline>
  </videojs-video>
  <!-- 控件 -->
</media-controller>
```

---

## JW Player

### 引入方式
```html
<script type="module" src="https://cdn.jsdelivr.net/npm/jwplayer-video-element@1.0/+esm"></script>
```

### 使用示例
```html
<media-controller>
  <jwplayer-video
    slot="media"
    src="video.mp4"
    playsinline>
  </jwplayer-video>
  <!-- 控件 -->
</media-controller>
```

---

## Shaka Player

### 引入方式
```html
<script type="module" src="https://cdn.jsdelivr.net/npm/shaka-video-element@1.0/+esm"></script>
```

### 使用示例
```html
<media-controller>
  <shaka-video
    slot="media"
    src="https://example.com/manifest.mpd"
    crossorigin
    playsinline>
  </shaka-video>
  <!-- 控件 -->
</media-controller>
```

---

## Wistia

### 引入方式
```html
<script type="module" src="https://cdn.jsdelivr.net/npm/wistia-video-element@1.0/+esm"></script>
```

### 使用示例
```html
<media-controller>
  <wistia-video
    slot="media"
    src="https://home.wistia.com/medias/VIDEO_ID"
    playsinline>
  </wistia-video>
  <!-- 控件 -->
</media-controller>
```

---

## Spotify Audio

### 引入方式
```html
<script type="module" src="https://cdn.jsdelivr.net/npm/spotify-audio-element@1.0/+esm"></script>
```

### 使用示例
```html
<media-controller audio>
  <spotify-audio
    slot="media"
    src="https://open.spotify.com/track/TRACK_ID">
  </spotify-audio>
  <!-- 控件 -->
</media-controller>
```

---

## 媒体元素对比表

| 媒体源 | CDN 包名 | 自适应码率 | 预览缩略图 | 章节 | 多音轨 |
|--------|----------|-----------|-----------|------|--------|
| HTML5 Video | - | ❌ | ✅* | ✅* | ✅* |
| HTML5 Audio | - | ❌ | ❌ | ❌ | ✅* |
| HLS | `hls-video-element` | ✅ | ✅ | ✅ | ✅ |
| DASH | `dash-video-element` | ✅ | ✅ | ✅ | ✅ |
| YouTube | `youtube-video-element` | ✅ | ❌ | ❌ | ❌ |
| Vimeo | `vimeo-video-element` | ✅ | ❌ | ❌ | ❌ |
| Mux | `@mux/mux-video` | ✅ | ✅ | ✅ | ✅ |
| Cloudflare | `cloudflare-video-element` | ✅ | ✅ | ✅ | ✅ |

*需要手动配置 track 元素

---

## 通用最佳实践

### 1. 始终使用 crossorigin 属性
```html
<video slot="media" src="video.mp4" crossorigin></video>
```

### 2. iOS 添加 playsinline
```html
<video slot="media" src="video.mp4" playsinline></video>
```

### 3. 预加载策略
```html
<!-- 只预加载元数据 -->
<video slot="media" src="video.mp4" preload="metadata"></video>

<!-- 完全预加载 -->
<video slot="media" src="video.mp4" preload="auto"></video>

<!-- 不预加载 -->
<video slot="media" src="video.mp4" preload="none"></video>
```

### 4. 多源回退
```html
<video slot="media">
  <source src="video.webm" type="video/webm">
  <source src="video.mp4" type="video/mp4">
  您的浏览器不支持视频播放。
</video>
```
