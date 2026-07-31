> 🌐 Language: [English](Multimodal) | **中文**

# 多模态(图片 / 语音 / 截图)

KinetAios 支持多模态输入:**图片附件**、**语音输入**和**区域截图**。无需打字即可发送视觉信息给 AI。

## 图片输入

- **附件**:点击输入栏的 📎 按钮选择图片文件(支持多选)。
- **粘贴**:`Ctrl/Cmd+V` 直接粘贴剪贴板图片。
- **拖放**:把图片文件拖入输入区域。
- 图片以 base64 发送给模型(需模型支持视觉)。
- Base64 图片块在用户消息气泡中隐藏(避免刷屏)。

## 语音输入

- **开关**:⚙ → 行为 → 语音输入(默认关闭)。
- **原理**:使用 VAD(语音活动检测)——不依赖 Web Speech API。`MediaRecorder` 录音,再由 API 转写成文字。
- **自动发送**:开启 `voiceAutoSend` 后,停止说话后转写文字自动发送。
- 点击输入栏的 🎤 按钮开始/停止录音。

### 常见问题

- **麦克风权限被拒**:首次点 🎤 时,系统会弹出麦克风权限请求,需允许。
- **无法转写**:检查网络连接(转写走 API,非本地)。
- **Web Speech API 问题**:因浏览器兼容性问题,已从 Web Speech API 改为 VAD 方案。

## 区域截图

- **截图**:点击输入栏的 📷 按钮(如果可见——某些版本因 bug 隐藏;见 [[Issues-Summary]])。
- **拖拽选区**:在屏幕上拖拽画选区矩形。选区裁剪为 base64 图片。
- **遮罩**:截图时半透明遮罩覆盖全屏。`mousemove`/`mouseup` 绑定到 `document` 防止事件泄漏。
- 截图后焦点自动回到输入框。

### 工作流程

1. `desktopCapturer.getSources()` 抓取屏幕。
2. 全屏遮罩(`div`)显示在所有窗口之上。
3. 用户拖拽选择区域。
4. 从完整截图中裁剪选区。
5. Base64 图片作为附件插入输入框。

### CSP 说明

CSP 必须允许 `data:` 和 `blob:` 在 `img-src` 中,base64 截图才能显示。这在 `index.html` 的 Content-Security-Policy meta 标签中配置。

## Visual Inspector

与截图相关但不同:**Visual Inspector** 可以在预览面板中圈选元素,发送给 AI 修改代码。

- **激活**:打开预览 tab,点击检查按钮。
- **点击元素**:在预览中点击任意元素选中。
- **发送给 AI**:选中元素的 HTML + 上下文作为 prompt 发送。
- **ESC**:取消检查模式。

详见 [[Files-and-Preview]] 的预览面板。

## 源文件

| 文件 | 作用 |
|---|---|
| `src/renderer/app.ts` | 输入栏按钮、图片/语音/截图处理 |
| `src/main/main.ts` | `desktopCapturer`、截图 IPC 处理 |
| `src/renderer/styles.css` | 遮罩、附件行、输入栏样式 |
