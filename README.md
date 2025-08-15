
一款功能强大的开源跨平台视频编辑工具，基于 Electron + React 构建，支持专业级视频编辑功能。
# Open Video Editor 🎬

一款功能强大的开源跨平台视频编辑工具，基于 Electron + React 构建，支持专业级视频编辑功能。

![Open Video Editor](https://img.shields.io/badge/version-1.0.0-blue.svg)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## ✨ 核心特性

### 🎥 专业视频编辑
- **多轨道时间轴**: 支持视频、音频、字幕多轨道编辑
- **精确剪辑**: 帧级精度的剪切、分割、合并操作
- **实时预览**: 所见即所得的编辑体验
- **拖拽操作**: 直观的片段拖拽和调整

### 🎨 丰富特效系统
- **实时滤镜**: 亮度、对比度、饱和度、色相、模糊等
- **滤镜预设**: 复古、黑白、暖色调、冷色调、戏剧化等风格
- **变换控制**: 位置、缩放、旋转、透明度调整
- **转场效果**: 淡入淡出、切换等过渡效果

### 🔊 专业音频处理
- **音量控制**: 精确的音量调节和静音功能
- **音频增益**: 专业级音频增益调整
- **淡入淡出**: 平滑的音频渐变效果
- **降噪处理**: 基于FFmpeg的音频降噪

### 📝 多语言字幕
- **字幕编辑**: 支持多种语言字幕添加
- **样式自定义**: 字体、大小、颜色、描边设置
- **位置调整**: 灵活的字幕位置和对齐方式
- **时间同步**: 精确的字幕时间轴同步

### 🎭 模板分享生态
- **模板创建**: 从当前片段创建可复用模板
- **模板库**: 内置丰富的滤镜和字幕模板
- **社区分享**: 导入导出.ovetmpl格式模板文件
- **一键应用**: 双击即可应用模板效果

## 🚀 快速开始

### 环境要求
- Node.js 16.0+
- npm 8.0+
- 支持的操作系统: Windows 10+, macOS 10.14+, Ubuntu 18.04+

### 安装步骤

1. **克隆项目**
```bash
git clone https://github.com/your-username/open-video-editor.git
cd open-video-editor
```

2. **安装依赖**
```bash
npm install --legacy-peer-deps
```

3. **启动开发环境**
```bash
npm run dev
```

4. **构建生产版本**
```bash
npm run build
npm run dist
```

### 使用方法

1. **创建项目**: 点击顶部"新建"按钮
2. **导入媒体**: 左侧媒体库点击"导入"选择视频、音频、图片
3. **编辑时间轴**: 将媒体拖拽到时间轴进行剪辑
4. **应用效果**: 右侧属性面板调整滤镜、变换等参数
5. **使用模板**: 左侧模板标签选择并应用预设模板
6. **导出视频**: 顶部菜单点击"导出"生成最终视频

## 🏗️ 技术架构

### 前端技术栈
- **React 18**: 现代化UI框架，支持Hooks和并发特性
- **Electron**: 跨平台桌面应用框架
- **styled-components**: CSS-in-JS样式解决方案
- **Context API**: 轻量级状态管理

### 核心模块
- **Timeline**: 多轨道时间轴编辑器
- **Preview**: 实时视频预览渲染器
- **PropertyPanel**: 片段属性编辑面板
- **TemplateSystem**: 模板管理和分享系统
- **ExportManager**: 视频导出和格式转换

### 视频处理
- **FFmpeg WebAssembly**: 强大的视频处理能力
- **Canvas 2D**: 实时视频帧渲染
- **Web Audio API**: 音频处理和分析

## 📁 项目结构

```
open-video-editor/
├── public/                 # 静态资源
├── src/
│   ├── components/         # React组件
│   │   ├── Header/        # 顶部菜单栏
│   │   ├── MediaLibrary/  # 媒体库
│   │   ├── Timeline/      # 时间轴编辑器
│   │   ├── Preview/       # 视频预览
│   │   ├── PropertyPanel/ # 属性面板
│   │   └── Templates/     # 模板系统
│   ├── contexts/          # React Context
│   ├── utils/             # 工具函数
│   │   ├── ffmpeg.js     # FFmpeg封装
│   │   ├── videoRenderer.js # 视频渲染器
│   │   ├── exportManager.js # 导出管理器
│   │   └── templateUtils.js # 模板工具
│   ├── templates/         # 模板管理
│   ├── styles/           # 全局样式
│   └── main/             # Electron主进程
├── docs/                 # 文档
└── dist/                 # 构建输出
```

## 🎯 功能特色

### 专业级编辑工具
- ✅ 多轨道时间轴编辑
- ✅ 精确的帧级剪辑
- ✅ 实时特效预览
- ✅ 专业音频处理
- ✅ 多语言字幕支持

### 现代化用户体验
- ✅ 深色主题界面
- ✅ 响应式布局设计
- ✅ 直观的拖拽操作
- ✅ 快捷键支持
- ✅ 撤销重做功能

### 强大的扩展性
- ✅ 模块化架构设计
- ✅ 插件系统支持
- ✅ 模板分享生态
- ✅ 开放的API接口
- ✅ 社区驱动开发

## 🔧 开发指南

### 开发环境设置
```bash
# 安装依赖
npm install --legacy-peer-deps

# 启动开发服务器
npm run dev

# 运行测试
npm test

# 代码格式化
npm run format

# 类型检查
npm run type-check
```

### 构建和发布
```bash
# 构建React应用
npm run build

# 构建Electron应用
npm run build-electron

# 打包分发版本
npm run dist

# 发布到各平台
npm run publish
```

### 贡献指南
1. Fork 项目到你的GitHub账户
2. 创建功能分支: `git checkout -b feature/amazing-feature`
3. 提交更改: `git commit -m 'Add amazing feature'`
4. 推送分支: `git push origin feature/amazing-feature`
5. 创建Pull Request

## 📊 性能优化

### 4K视频支持
- **硬件加速**: 利用GPU加速视频处理
- **内存管理**: 智能的资源缓存和释放
- **渲染优化**: 高效的Canvas 2D渲染管线
- **预加载策略**: 媒体资源预加载和缓存

### 用户体验优化
- **响应式设计**: 适配不同屏幕尺寸
- **加载优化**: 懒加载和代码分割
- **错误处理**: 完善的错误边界和恢复机制
- **性能监控**: 实时性能指标监控

## 🌟 导出预设

### 社交媒体优化
- **YouTube 1080p**: 1920x1080, 30fps, 高质量
- **YouTube 720p**: 1280x720, 30fps, 中等质量
- **Instagram Story**: 1080x1920, 30fps, 高质量
- **TikTok**: 1080x1920, 30fps, 高质量
- **Web优化**: 1280x720, 24fps, 中等质量

### 自定义导出
- **格式支持**: MP4, AVI, MOV, WebM
- **编码器**: H.264, H.265, VP9
- **质量设置**: 低、中、高、超高四档
- **分辨率**: 支持从480p到4K的各种分辨率

## 🤝 社区与支持

### 获取帮助
- 📖 [用户手册](docs/user-guide.md)
- 🔧 [开发文档](docs/developer-guide.md)
- 🎭 [模板分享指南](COMMUNITY.md)
- 🐛 [问题反馈](https://github.com/your-username/open-video-editor/issues)

### 社区资源
- 💬 [讨论区](https://github.com/your-username/open-video-editor/discussions)
- 🎨 [模板库](https://templates.openvideo.editor)
- 📺 [视频教程](https://youtube.com/openvideo-editor)
- 🌐 [官方网站](https://openvideo.editor)

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🙏 致谢

感谢所有为这个项目做出贡献的开发者和社区成员！

### 核心贡献者
- [@your-username](https://github.com/your-username) - 项目创始人
- [@contributor1](https://github.com/contributor1) - 核心开发者
- [@contributor2](https://github.com/contributor2) - UI/UX设计师

### 特别感谢
- [FFmpeg](https://ffmpeg.org/) - 强大的多媒体处理框架
- [Electron](https://electronjs.org/) - 跨平台桌面应用框架
- [React](https://reactjs.org/) - 用户界面构建库

---

⭐ 如果这个项目对你有帮助，请给我们一个星标！

🚀 让我们一起构建更好的开源视频编辑工具！
