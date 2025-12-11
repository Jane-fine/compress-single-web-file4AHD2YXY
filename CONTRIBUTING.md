# 👨‍💻 开发者贡献指南 (Contributing Guide)

感谢你有兴趣改进这个小工具！

## 项目结构
本项目非常简单，核心只有一个文件：
*   `compress-docx.html`: 包含了所有的 HTML 结构、CSS 样式（Tailwind CDN）和 JavaScript 逻辑。

## 🚧 已知问题 (Known Issues)

目前最大的痛点是 **Word 导出功能 (`exportWord` 函数)**。

### 问题描述
目前的实现方式是利用 Browser 的 Blob 功能，生成一个带有 `application/msword` MIME 类型的 HTML 文件，并将其后缀伪装成 `.doc`。

**缺点**：
1.  **本质是 HTML**：这并不是一个真正的二进制 Office Word 文档 (`.docx`)。
2.  **样式兼容性差**：
    *   虽然在 WPS 和新版 Office 中打开效果尚可，但在某些旧版本 Word 中可能会提示“格式不匹配”。
    *   CSS 样式的还原度有限（例如 Font Size 的精确控制、Page Break 的处理）。
3.  **图片处理**：Base64 编码的图片会导致文件体积巨大。

### 🆘 如果你想贡献代码
我们需要一个更优雅的 Word 导出方案！

**改进方向**：
1.  **使用 `docx.js`**：引入 `docx` 库，在前端生成真正的 `.docx` 文件。
    *   难点：需要重新编写一套从 HTML 到 docx 节点的映射逻辑，且要保持“双面排版”和“智能缩放”的特性。
2.  **优化现有 HTML 导出**：改进 `exportWord` 中的内联 CSS 和 XML 命名空间定义，使其更符合 Word 的 Web 视图标准。

欢迎提交 PR 或 Issue！
