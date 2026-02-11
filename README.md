# Pet-Assistant

一个基于 Vite 的单页宠物互动应用。  
应用会在检测到狗或鸟时触发互动，也支持通过麦克风监听叫声/说话声（例如鹦鹉学话）来触发互动反馈。

## 功能特性

- 画面识别：调用 TensorFlow.js + COCO-SSD 识别 `dog` / `bird`
- 声音触发：麦克风检测狗叫、鸟叫、说话声并触发互动
- 互动反馈：闪光动画 + 音效回放 + 状态徽章
- 音效系统：狗叫预设、鸟叫预设、自定义音频上传、音量调节
- 灵敏度调节：声音触发灵敏度可调，自动保存到本地
- PWA 支持：可安装到手机，带离线缓存（Service Worker）

## 项目结构

```txt
.
|- index.html                  # UI + CSS + JS（核心逻辑）
|- public/
|  |- sw.js                    # Service Worker
|  |- manifest.webmanifest     # PWA 清单
|  |- icon-*.png / icon.svg    # 图标
|  \- IMG_*.jpg                # 展示图片
|- package.json
\- README.md
```

## 本地开发

```bash
npm install
npm run dev -- --host
```

默认访问：

- 本机：`http://localhost:5173`
- 局域网：终端会显示 LAN 地址（用于手机联调）

## 生产构建与预览

```bash
npm run build
npm run preview -- --host
```

## 手机端使用说明

- 相机权限：用于识别狗/鸟画面
- 麦克风权限：用于监听叫声/说话声触发互动
- 建议在 `http://localhost` 或 `HTTPS` 下访问（相机/麦克风权限要求）

## Cloudflare Pages 部署

1. 将本仓库连接到 Cloudflare Pages
2. 构建配置：
   - Framework preset: `Vite`
   - Build command: `npm run build`
   - Build output directory: `dist`
3. 点击 Deploy

> 提示：更新 `public/sw.js` 核心资源或逻辑时，建议同步升级缓存版本号，避免旧缓存干扰。

## 技术栈

- Vite 5
- TensorFlow.js
- COCO-SSD
- 原生 HTML/CSS/JavaScript
