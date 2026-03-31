# API Reference

本文档提供 Media Chrome 的完整 API 参考。

> 详细的组件 API 请查看 `references/components/` 目录下的各组件文档。

---

## 快速链接

### 组件文档
- [media-controller](./components/media-controller.md) - 核心控制器
- [buttons](./components/buttons.md) - 按钮组件
- [ranges](./components/ranges.md) - 滑块组件
- [displays](./components/displays.md) - 显示组件
- [menus](./components/menus.md) - 菜单组件

### 核心文档
- [architecture](./architecture.md) - 架构设计
- [slots-positioning](./slots-positioning.md) - Slot 和定位
- [responsive-design](./responsive-design.md) - 响应式设计
- [keyboard-shortcuts](./keyboard-shortcuts.md) - 键盘快捷键
- [internationalization](./internationalization.md) - 国际化
- [css-variables](./css-variables.md) - CSS 变量
- [media-events](./media-events.md) - 事件系统
- [media-store](./media-store.md) - MediaStore

### 其他文档
- [supported-media-elements](./supported-media-elements.md) - 支持的媒体源
- [best-practices](./best-practices.md) - 最佳实践
- [troubleshooting](./troubleshooting.md) - 踩坑指南
- [themes](./themes.md) - 主题系统
- [api-quick-reference](./api-quick-reference.md) - API 快速参考

---

## 组件完整列表

### 容器组件
| 组件 | 文档 |
|------|------|
| `<media-controller>` | [详细文档](./components/media-controller.md) |
| `<media-control-bar>` | 基础用法 |

### 按钮组件
| 组件 | 功能 | 文档 |
|------|------|------|
| `<media-play-button>` | 播放/暂停 | [详细文档](./components/buttons.md) |
| `<media-mute-button>` | 静音 | [详细文档](./components/buttons.md) |
| `<media-fullscreen-button>` | 全屏 | [详细文档](./components/buttons.md) |
| `<media-pip-button>` | 画中画 | [详细文档](./components/buttons.md) |
| `<media-airplay-button>` | AirPlay | [详细文档](./components/buttons.md) |
| `<media-cast-button>` | Chromecast | [详细文档](./components/buttons.md) |
| `<media-captions-button>` | 字幕 | [详细文档](./components/buttons.md) |
| `<media-loop-button>` | 循环 | [详细文档](./components/buttons.md) |
| `<media-playback-rate-button>` | 播放速率 | [详细文档](./components/buttons.md) |
| `<media-seek-forward-button>` | 快进 | [详细文档](./components/buttons.md) |
| `<media-seek-backward-button>` | 快退 | [详细文档](./components/buttons.md) |
| `<media-live-button>` | 直播 | [详细文档](./components/buttons.md) |

### 滑块组件
| 组件 | 功能 | 文档 |
|------|------|------|
| `<media-time-range>` | 时间轴 | [详细文档](./components/ranges.md) |
| `<media-volume-range>` | 音量 | [详细文档](./components/ranges.md) |

### 显示组件
| 组件 | 功能 | 文档 |
|------|------|------|
| `<media-time-display>` | 时间显示 | [详细文档](./components/displays.md) |
| `<media-duration-display>` | 时长显示 | [详细文档](./components/displays.md) |
| `<media-text-display>` | 文本显示 | [详细文档](./components/displays.md) |
| `<media-poster-image>` | 封面图片 | [详细文档](./components/displays.md) |
| `<media-loading-indicator>` | 加载指示器 | [详细文档](./components/displays.md) |
| `<media-preview-thumbnail>` | 预览缩略图 | [详细文档](./components/displays.md) |
| `<media-preview-time-display>` | 预览时间 | [详细文档](./components/displays.md) |
| `<media-preview-chapter-display>` | 预览章节 | [详细文档](./components/displays.md) |

### 菜单组件
| 组件 | 功能 | 文档 |
|------|------|------|
| `<media-settings-menu>` | 设置菜单 | [详细文档](./components/menus.md) |
| `<media-settings-menu-item>` | 菜单项 | [详细文档](./components/menus.md) |
| `<media-captions-menu>` | 字幕菜单 | [详细文档](./components/menus.md) |
| `<media-rendition-menu>` | 画质菜单 | [详细文档](./components/menus.md) |
| `<media-audio-track-menu>` | 音轨菜单 | [详细文档](./components/menus.md) |
| `<media-playback-rate-menu>` | 速率菜单 | [详细文档](./components/menus.md) |
