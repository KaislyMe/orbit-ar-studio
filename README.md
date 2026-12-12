# Orbit Studio

[打开制作台](https://kaislyme.github.io/orbit-ar-studio/) · [体验星际漫游](https://kaislyme.github.io/orbit-ar-studio/demo.html) · [打开作品播放器](https://kaislyme.github.io/orbit-ar-studio/view.html) · [下载示例识别图](./ORBIT-01.png)

用一张照片、一张海报或一张卡片制作图片追踪 AR。项目基于 Orbit V2 图像追踪引擎，全部运行依赖随页面提供，无需下载 App 或登录。

## 开始制作

1. 在电脑打开制作台。可直接编辑示例，或点左上角项目名新建空白项目。
2. 上传识别图。点击缩略图可以检查关键点分布。
3. 添加图片、文字、音视频、内置模型或 GLB，拖动摆放，编辑动画与点击行为。
4. 手机与电脑分别打开作品和识别图。在手机系统浏览器中允许相机，对准识别图。

## 作品分享

- 轻量作品可生成直接体验二维码，作品数据随链接传递。修改后请重新生成，旧链接仍可使用。
- 容量超过二维码限制时，先导出 .orbit.json 文件并发给观众。观众扫码打开播放器后，选择收到的文件即可体验。
- 若需要独立的长期网址，可下载作品 HTML，将它放在 HTTPS 静态站点上，然后使用制作台的「网址转二维码」。
- 草稿按浏览器本地保存，清除浏览器数据前请先导出备份。项目文件与独立 HTML 包含全部素材，包括隐藏图层。请仅分享有权公开的内容。

## 部署

这是用于 GitHub Pages 的静态发布包。保留目录结构，将 index.html、demo.html、view.html、ORBIT-01.png 放在同一 HTTPS 目录即可。使用支持 WebGL 2 的现代 Chrome、Edge 或 Safari。手机内置浏览器若不能打开相机，请换用系统浏览器。

渲染与界面使用 Three.js、Lucide 和 QR Code Generator。许可信息随各 HTML 文件提供。
