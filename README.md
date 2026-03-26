# Media Chrome Skills

为 Media Chrome 组件库创建的完整技能包，用于指导开发人员快速上手使用，也可提供给 AI 识别组件库的用法、最佳实践和踩坑指南。

## 📦 包含内容

### 📚 参考文档（references/）

1. **components-catalog.md** - 完整组件清单和 API
   - 所有控制组件的详细说明
   - 属性、状态、Slots 一览
   - 组件组合模式

2. **css-variables.md** - 所有 CSS 变量列表
   - 颜色、背景、尺寸、字体变量
   - 时间轴、菜单、对话框特定变量
   - 主题定制示例

3. **supported-media-elements.md** - 支持的媒体源详解
   - 10+ 媒体源（YouTube、HLS、DASH 等）
   - 每种媒体源的接入示例
   - 配置参数说明

4. **best-practices.md** - 详细最佳实践
   - 性能优化技巧
   - 可访问性（a11y）指南
   - 框架集成（React、Vue、Angular）
   - 内存管理

5. **troubleshooting.md** - 完整踩坑指南
   - 10+ 常见问题及解决方案
   - React 框架兼容性
   - 移动端、全屏、时间轴问题
   - 调试技巧

6. **media-events.md** - 所有事件类型
   - 请求事件 vs 状态变更事件
   - 完整事件列表和用法
   - 事件监听示例

7. **media-store.md** - MediaStore 使用详解
   - React hooks 使用指南
   - `useMediaState`、`useMediaDispatch` 等
   - TypeScript 支持

8. **themes.md** - 主题系统
   - CSS 变量主题定制
   - 预设主题（暗色、亮色、品牌）
   - 响应式主题
   - Netflix、YouTube、Spotify 风格示例

### 💻 示例文件（examples/）

1. **basic-video.html** - 最小视频播放器
2. **basic-audio.html** - 最小音频播放器
3. **advanced-controls.html** - 完整控件演示
4. **hls-streaming.html** - HLS 流媒体播放
5. **youtube-embed.html** - YouTube 嵌入
6. **dark-theme.html** - 暗色主题定制
7. **responsive.html** - 响应式布局
8. **state-events.html** - 状态事件监听

## 🚀 快速开始

### 1. 安装 Skill

将打包的 `media-chrome-skills.zip` 文件导入到 AI 助手中。

### 2. 使用 Skill

在对话中提及 Media Chrome 相关的需求，AI 会自动识别并使用此 skill：

- "创建一个视频播放器"
- "使用 Media Chrome 搭建音频播放器"
- "定制播放器样式"
- "接入 HLS 流媒体"

### 3. 查看示例

直接打开 `examples/` 目录下的 HTML 文件，在浏览器中查看效果。

## 📖 文档结构

```
media-chrome-skills/
├── SKILL.md                    # 主技能文档（核心指南）
├── README.md                   # 本文件
├── examples/                   # 示例文件
│   ├── basic-video.html
│   ├── basic-audio.html
│   ├── advanced-controls.html
│   ├── hls-streaming.html
│   ├── youtube-embed.html
│   ├── dark-theme.html
│   ├── responsive.html
│   └── state-events.html
├── references/                 # 参考文档
│   ├── components-catalog.md
│   ├── css-variables.md
│   ├── supported-media-elements.md
│   ├── best-practices.md
│   ├── troubleshooting.md
│   ├── media-events.md
│   ├── media-store.md
│   └── themes.md
├── scripts/                    # 脚本文件（预留）
└── assets/                     # 资源文件（预留）
```

## 🎯 使用场景

### 对于开发人员

1. **快速上手** - 查看 `SKILL.md` 的快速开始部分
2. **组件查询** - 参考 `components-catalog.md`
3. **样式定制** - 查看 `css-variables.md` 和 `themes.md`
4. **解决问题** - 参考 `troubleshooting.md`
5. **学习最佳实践** - 阅读 `best-practices.md`

### 对于 AI 助手

AI 助手会根据用户的问题自动加载相关的参考文档：

- 创建播放器 → 加载 `SKILL.md` + `components-catalog.md`
- 定制样式 → 加载 `css-variables.md` + `themes.md`
- 接入媒体源 → 加载 `supported-media-elements.md`
- 解决问题 → 加载 `troubleshooting.md`
- 监听事件 → 加载 `media-events.md`
- React 开发 → 加载 `media-store.md`

## 🔧 技术信息

- **版本**: Media Chrome v4.x
- **技术栈**: Web Components, Shadow DOM, TypeScript
- **浏览器支持**: Chrome, Firefox, Safari, Edge
- **框架兼容**: React, Vue, Angular, Svelte

## 📝 维护说明

### 更新 Skill

当 Media Chrome 发布新版本时，需要更新：

1. 检查新增组件 → 更新 `components-catalog.md`
2. 检查新增 CSS 变量 → 更新 `css-variables.md`
3. 检查新增事件 → 更新 `media-events.md`
4. 检查新增媒体元素 → 更新 `supported-media-elements.md`
5. 收集新问题 → 更新 `troubleshooting.md`

### 添加新示例

在 `examples/` 目录下添加新的 HTML 文件，然后在 `SKILL.md` 中引用。

### 重新打包

修改后使用打包脚本重新生成 zip 文件：

```bash
python3 scripts/package_skill.py /path/to/media-chrome-skills
```

## 🌟 特色亮点

1. **完整性** - 覆盖所有核心功能和使用场景
2. **实用性** - 提供大量可直接使用的代码示例
3. **结构化** - 清晰的文档组织和层次结构
4. **AI 友好** - 专为 AI 理解和调用设计
5. **持续更新** - 随 Media Chrome 版本更新

## 📚 相关资源

- 官方文档: https://media-chrome.org/docs
- GitHub 仓库: https://github.com/muxinc/media-chrome
- 在线示例: https://media-chrome.mux.dev/examples/vanilla/
- NPM 包: https://www.npmjs.com/package/media-chrome

## 📄 许可证

本 skill 基于 Media Chrome 项目创建，遵循 Apache 2.0 许可证。

---

**创建时间**: 2025-03-26  
**作者**: AI Assistant  
**版本**: 1.0.0
