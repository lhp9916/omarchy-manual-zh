# Omarchy 手册（中文版）

Omarchy 官方手册的简体中文离线版本，保留了原站的 HTML 样式与结构。

## 使用方法

### 直接浏览（file://）
双击 `manual/index.html` 即可浏览。所有 CSS、字体、JS 与图片均已下载到本地，
无需联网即可正常显示样式与内容。**注意**：直接用 `file://` 打开时，页面顶部
搜索框无法工作（浏览器禁止 `file://` 下 fetch 本地文件，属浏览器限制）。

### 本地服务器（推荐，含搜索功能）
在 `omarchy-manual-zh` 目录下启动任意静态服务器，例如：

```
python -m http.server 8080
```

然后访问 <http://localhost:8080/manual/> 。这样样式、图片以及站内搜索
（快捷键 `/`）都能正常工作。

## 目录结构

```
omarchy-manual-zh/
├── assets/                 # 本地资源（从 omarchy.org 下载）
│   ├── css/                # 原站样式表
│   ├── js/                 # 页面脚本（含搜索模块）
│   ├── fonts/              # JetBrains Mono 字体
│   └── images/             # favicon
├── manual/                 # 手册正文（52 个 HTML 页面）
│   ├── index.html          # 入口页：欢迎使用 Omarchy！
│   ├── toc/index.html      # 目录页
│   ├── <章节>/index.html   # 各章节
│   ├── images/             # 手册插图
│   └── search-index.json   # 站内搜索索引（中文）
└── manual-en-backup/       # 英文原版备份
```

## 翻译说明

- 正文、标题、侧边栏目录、翻页导航均已翻译为简体中文
- 命令、代码、配置项、快捷键、应用名等技术内容保留英文
- `<html lang="zh-CN">`，站内链接已改为相对路径，样式资源链接指向本地
