# ✂️ SVG 路径隐藏编辑器 (SVG Path Hider)

**一个简单快捷的 SVG 路径隐藏/显示编辑器**  
**A Simple and Fast SVG Path Hider Editor**

![Version](https://img.shields.io/badge/version-3.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Languages](https://img.shields.io/badge/languages-4-orange)

---

## 🌟 特性 Features

- ✨ **单文件设计** - 只有一个 HTML 文件，零依赖  
  **Single File Design** - Only one HTML file, zero dependencies
- 🌍 **多语言支持** - 中文、English、日本語、한국어  
  **Multi-language Support** - 中文、English、日本語、한국어
- 🎨 **现代化 UI** - 渐变色彩，流畅动画  
  **Modern UI** - Gradient colors, smooth animations
- 🚀 **即开即用** - 双击即可使用，无需安装  
  **Ready to Use** - Double-click to use, no installation needed
- 💾 **安全可靠** - 支持 20 次撤销操作  
  **Safe & Reliable** - Supports 20 undo operations

---

## 📖 功能 Functions

### 核心功能 Core Features

- 🔍 **鼠标悬停高亮** - 路径和列表项双向联动高亮  
  **Mouse Hover Highlight** - Bidirectional linkage highlight
- 👆 **点击切换** - 一键隐藏/显示 SVG 路径  
  **Click to Toggle** - One-click hide/show SVG paths
- 🗑️ **批量删除** - 删除所有隐藏的路径  
  **Batch Delete** - Delete all hidden paths
- ↶ **撤销历史** - 支持 20 次撤销操作  
  **Undo History** - Supports 20 undo operations
- 💾 **保存修改** - 下载编辑后的 SVG 文件  
  **Save Changes** - Download edited SVG files
- 📊 **实时统计** - 显示路径数量统计  
  **Real-time Stats** - Display path count statistics

### 多语言界面 Multi-language Interface

| 语言 Language | 名称 Name |
|------|------|
| 🇨🇳 简体中文 | SVG 路径隐藏编辑器 |
| 🇺🇸 English | SVG Path Hider |
| 🇯🇵 日本語 | SVG パス非表示エディタ |
| 🇰🇷 한국어 | SVG 경로 숨김 편집기 |

---

## 🚀 使用方法 How to Use

### 快速开始 Quick Start

1. **下载** - 下载 `svg-path-editor-final.html` 文件  
   **Download** - Download `svg-path-editor-final.html` file
2. **打开** - 双击文件在浏览器中打开  
   **Open** - Double-click to open in browser
3. **加载** - 点击"打开 SVG 文件"按钮加载你的 SVG  
   **Load** - Click "Open SVG File" to load your SVG
4. **编辑** - 点击路径或列表项来隐藏/显示  
   **Edit** - Click paths or list items to hide/show
5. **保存** - 点击"保存修改"下载编辑后的文件  
   **Save** - Click "Save Changes" to download edited file

### 操作指南 Operation Guide

#### 隐藏路径 Hide Paths
- **方法 1**：直接点击 SVG 画布中的路径  
  **Method 1**: Click directly on the path in SVG canvas
- **方法 2**：点击右侧列表中的"隐藏"按钮  
  **Method 2**: Click "Hide" button in the right list
- **方法 3**：点击右侧列表项  
  **Method 3**: Click the list item on the right

#### 显示路径 Show Paths
- 点击已隐藏路径的列表项  
  Click the list item of hidden path
- 点击"显示"按钮  
  Click "Show" button

#### 批量操作 Batch Operations
- **全部显示**：显示所有路径  
  **Show All**: Display all paths
- **全部隐藏**：隐藏所有路径  
  **Hide All**: Hide all paths
- **删除隐藏的**：永久删除已隐藏的路径  
  **Delete Hidden**: Permanently delete hidden paths

#### 撤销操作 Undo Operations
- 点击"↶ 撤销"按钮恢复上一步操作  
  Click "↶ Undo" button to restore previous operation
- 点击撤销历史中的项目快速恢复到该状态  
  Click items in undo history to quickly restore to that state
- 支持最多 20 次撤销  
  Supports up to 20 undo operations

---

## 💡 使用场景 Use Cases

### 适合人群 Target Users
- 🎨 平面设计师 Graphic Designers
- 🖌️ 插画师 Illustrators
- 🔧 工程师 Engineers
- 📐 制图师 Drafters
- 🎯 SVG 爱好者 SVG Enthusiasts

### 适用场景 Application Scenarios
- 简化复杂 SVG 图形 Simplify complex SVG graphics
- 删除不需要的路径 Remove unwanted paths
- 优化 SVG 文件结构 Optimize SVG file structure
- 准备激光切割文件 Prepare laser cutting files
- 准备 CNC 加工文件 Prepare CNC machining files
- 创建简洁轮廓图 Create clean contour drawings

---

## 🛠️ 技术说明 Technical Info

### 技术栈 Tech Stack
- HTML5
- CSS3 (Gradient, Flexbox, Grid)
- JavaScript (ES6+)
- SVG DOM API

### 浏览器兼容性 Browser Compatibility
- ✅ Chrome / Edge (推荐 Recommended)
- ✅ Firefox
- ✅ Safari
- ⚠️ IE11 (部分功能可能不支持 Some features may not work)

### 系统要求 System Requirements
- Windows / macOS / Linux
- 现代浏览器 Modern Browser (Chrome 60+)
- 无需安装任何依赖 No dependencies required

---

## 📁 文件说明 File Structure

```
svg-path-editor-final/
├── svg-path-editor-final.html    # 主程序 Main Program
├── README.md                      # 使用说明 Documentation
└── LICENSE                        # MIT 开源协议 MIT License
```

---

## ⌨️ 快捷键 Keyboard Shortcuts

| 快捷键 Shortcut | 功能 Function |
|--------|------|
| `Ctrl + O` | 打开文件 Open File |
| `Ctrl + S` | 保存修改 Save Changes |
| `Ctrl + Z` | 撤销 Undo |
| `Delete` | 删除隐藏的路径 Delete Hidden Paths |

---

## 📝 更新日志 Changelog

### v3.0 (2026-03-12)
- ✨ 新增多语言支持（4 种语言）  
  Added multi-language support (4 languages)
- 🎨 全新 UI 设计，渐变色彩主题  
  New UI design with gradient color theme
- 🔧 修复语言切换功能  
  Fixed language switching
- 📊 新增实时路径统计  
  Added real-time path statistics
- 💾 改进保存功能  
  Improved save function
- ↶ 支持 20 次撤销历史  
  Supports 20 undo history

### v2.0
- ✨ 新增撤销功能  
  Added undo function
- 🎨 改进路径高亮效果  
  Improved path highlight effect
- 🔧 优化性能  
  Optimized performance

### v1.0
- 🎉 首次发布  
  Initial release
- ✨ 基础路径隐藏/显示功能  
  Basic path hide/show functionality

---

## 🤝 贡献 Contributing

欢迎提交 Issue 和 Pull Request！  
Issues and Pull Requests are welcome!

### 报告问题 Reporting Issues
1. 描述问题 Describe the problem
2. 提供复现步骤 Provide reproduction steps
3. 附上截图（如有） Attach screenshots (if any)

### 功能建议 Feature Requests
1. 描述功能 Describe the feature
2. 说明使用场景 Explain use case
3. 提供示例（如有） Provide examples (if any)

---

## 📄 开源协议 License

MIT License

Copyright (c) 2026 Qwen3.5

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## 📬 联系方式 Contact

**作者 Author**：Qwen3.5  
**标语 Slogan**：我来自意外 (I come from an accident)

---

## 🙏 致谢 Acknowledgments

感谢所有使用和支持本项目的用户！  
Thanks to all users who use and support this project!

---

**Made with ❤️ by Qwen3.5**
