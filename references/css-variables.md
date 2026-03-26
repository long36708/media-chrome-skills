# Media Chrome CSS 变量完整列表

## 颜色变量

### 主要颜色
```css
--media-primary-color: #0078ff;
```
主色调，用于进度条、高亮等。

### 文本颜色
```css
--media-text-color: #ffffff;
```
文本颜色。

### 图标颜色
```css
--media-icon-color: #ffffff;
```
图标颜色。

### 次要颜色
```css
--media-secondary-color: #ffffff;
```
次要颜色。

---

## 控件背景变量

### 默认背景
```css
--media-control-background: rgba(20, 20, 30, 0.7);
```
控件背景颜色。

### 悬停背景
```css
--media-control-hover-background: rgba(50, 50, 60, 0.9);
```
控件悬停时的背景颜色。

### 过渡时间
```css
--media-control-hover-transition: background 0.15s linear;
```
悬停过渡效果。

---

## 控件尺寸变量

### 控件高度
```css
--media-control-height: 48px;
```
控制条高度。

### 控件内边距
```css
--media-control-padding: 10px;
```
控件内边距。

### 按钮图标尺寸
```css
--media-button-icon-width: 24px;
--media-button-icon-height: 24px;
```
按钮图标尺寸。

---

## 字体变量

### 字体族
```css
--media-font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```
字体族。

### 字体大小
```css
--media-font-size: 14px;
```
字体大小。

### 字体粗细
```css
--media-font-weight: 500;
```
字体粗细。

---

## 时间轴特定变量

### 缓冲颜色
```css
--media-time-range-buffered-color: rgba(255, 255, 255, 0.4);
```
缓冲进度颜色。

### 进度颜色
```css
--media-time-range-progress-color: var(--media-primary-color);
```
播放进度颜色。

### 轨道背景
```css
--media-range-track-background: rgba(255, 255, 255, 0.2);
```
时间轴轨道背景。

### 滑块颜色
```css
--media-range-thumb-background: var(--media-primary-color);
```
滑块颜色。

### 滑块高度
```css
--media-range-thumb-height: 16px;
--media-range-thumb-width: 16px;
```
滑块尺寸。

### 轨道高度
```css
--media-range-track-height: 4px;
```
轨道高度。

---

## 预览缩略图变量

### 预览背景
```css
--media-preview-thumbnail-background: #000;
```
预览缩略图背景。

### 预览边框
```css
--media-preview-thumbnail-border: 2px solid rgba(255, 255, 255, 0.2);
--media-preview-thumbnail-border-radius: 4px;
```
预览边框样式。

### 预览尺寸
```css
--media-preview-thumbnail-width: 160px;
--media-preview-thumbnail-height: 90px;
--media-preview-thumbnail-max-width: 180px;
--media-preview-thumbnail-max-height: 120px;
```
预览缩略图尺寸。

---

## 预览时间显示变量

### 预览时间背景
```css
--media-preview-time-background: rgba(0, 0, 0, 0.8);
```
预览时间背景。

### 预览时间边框
```css
--media-preview-time-border-radius: 4px;
```
预览时间边框圆角。

---

## 音量滑块变量

### 音量轨道高度
```css
--media-volume-range-track-height: 4px;
```
音量轨道高度。

### 音量滑块尺寸
```css
--media-volume-range-thumb-height: 14px;
--media-volume-range-thumb-width: 14px;
```
音量滑块尺寸。

---

## 菜单变量

### 菜单背景
```css
--media-menu-background: rgba(20, 20, 30, 0.95);
```
菜单背景。

### 菜单边框
```css
--media-menu-border-radius: 8px;
--media-menu-box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
```
菜单边框和阴影。

### 菜单项高度
```css
--media-menu-item-height: 40px;
```
菜单项高度。

### 菜单项悬停背景
```css
--media-menu-item-hover-background: rgba(255, 255, 255, 0.1);
```
菜单项悬停背景。

---

## 对话框变量

### 对话框背景
```css
--media-dialog-background: rgba(20, 20, 30, 0.95);
```
对话框背景。

### 对话框边框
```css
--media-dialog-border-radius: 12px;
--media-dialog-box-shadow: 0 8px 40px rgba(0, 0, 0, 0.6);
```
对话框边框和阴影。

---

## 加载指示器变量

### 加载指示器颜色
```css
--media-loading-indicator-color: var(--media-primary-color);
```
加载指示器颜色。

### 加载指示器尺寸
```css
--media-loading-indicator-size: 48px;
```
加载指示器尺寸。

---

## 工具提示变量

### 工具提示背景
```css
--media-tooltip-background: rgba(0, 0, 0, 0.9);
```
工具提示背景。

### 工具提示边框
```css
--media-tooltip-border-radius: 4px;
```
工具提示边框圆角。

### 工具提示内边距
```css
--media-tooltip-padding: 6px 10px;
```
工具提示内边距。

---

## 阴影变量

### 控件阴影
```css
--media-control-shadow: none;
```
控件阴影。

---

## 过渡变量

### 控件过渡
```css
--media-control-transition: opacity 0.25s linear;
```
控件显示/隐藏过渡。

---

## 使用示例

### 暗色主题
```css
media-controller {
  --media-primary-color: #00d4ff;
  --media-text-color: #ffffff;
  --media-icon-color: #ffffff;
  --media-control-background: rgba(0, 0, 0, 0.8);
  --media-control-hover-background: rgba(0, 212, 255, 0.2);
  --media-time-range-buffered-color: rgba(255, 255, 255, 0.3);
}
```

### 亮色主题
```css
media-controller {
  --media-primary-color: #0078ff;
  --media-text-color: #000000;
  --media-icon-color: #000000;
  --media-control-background: rgba(255, 255, 255, 0.9);
  --media-control-hover-background: rgba(0, 120, 255, 0.1);
  --media-time-range-buffered-color: rgba(0, 0, 0, 0.2);
}
```

### 紧凑布局
```css
media-controller {
  --media-control-height: 40px;
  --media-control-padding: 8px;
  --media-button-icon-width: 20px;
  --media-button-icon-height: 20px;
  --media-font-size: 12px;
  --media-range-track-height: 3px;
  --media-range-thumb-height: 12px;
  --media-range-thumb-width: 12px;
}
```

### 自定义品牌色
```css
media-controller {
  --media-primary-color: #ff6b6b;
  --media-control-background: rgba(45, 45, 45, 0.9);
  --media-control-hover-background: rgba(255, 107, 107, 0.2);
}
```
