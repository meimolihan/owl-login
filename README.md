# 🦉 不偷看密码的超萌猫头鹰登录页

> 一个用 CSS + jQuery 打造的拟物风格登录页面，猫头鹰会在你输入密码时遮住眼睛——太有安全感了！

## ✨ 功能特色

- 🦉 **猫头鹰护盾**：输入密码时，猫头鹰双手抬起遮住眼睛，账号输入时则正常待机
- 🎨 **毛玻璃质感**：登录卡片采用 `backdrop-filter` 磨砂玻璃效果
- 🌈 **渐变背景**：蓝色 → 薄荷绿的柔和渐变，视觉舒适
- 📱 **响应式适配**：支持移动端缩放禁用，完美适配各种屏幕

## 🎥 演示视频

<video src="owl-login.mp4" controls width="640" preload="metadata"></video>

## 🗂️ 项目结构

```
新建文件夹/
├── owl.html              # 页面入口（HTML + jQuery 交互逻辑）
├── owl.mp4               # 演示视频
├── css/
│   ├── owl.css           # 全部样式（含动画）
│   └── images/
│       ├── owl-login.png     # 猫头鹰身体精灵图
│       └── owl-login-arm.png # 猫头鹰翅膀精灵图
└── README.md             # 本文档
```

## 🚀 快速开始

### 方法一：直接打开
双击 `owl.html` 即可在浏览器中运行，无需任何服务器或构建工具。

### 方法二：本地服务器（推荐开发时使用）

```bash
# Python 3
python -m http.server 8080

# 或 Node.js（需安装 http-server）
npx http-server . -p 8080
```

然后访问：**http://localhost:8080/owl.html**

## 🎮 交互说明

| 操作 | 效果 |
|------|------|
| 聚焦「账号」输入框 | 猫头鹰正常待机 |
| 聚焦「密码」输入框 | 🦉 双手抬起遮眼！|
| 离开输入框 | 猫头鹰双手放下 |

## 🛠️ 技术栈

- **HTML5** — 语义化页面结构
- **CSS3** — 关键帧动画、`backdrop-filter` 磨砂玻璃、`transform` 变换
- **jQuery 3.6** — 密码框聚焦/失焦事件监听
- **纯 CSS Sprite** — 猫头鹰身体与翅膀图片精灵

## 📌 注意事项

- 依赖 CDN 加载 jQuery，需保持网络连接
- 图片路径为相对路径，请勿移动 `css/images/` 目录
- 动画使用 `cubic-bezier` 缓动曲线，建议在 Chrome / Edge 等现代浏览器中体验
