# 技术架构

项目采用原生 JavaScript ES Modules、HTML/CSS、Canvas 2D、Three.js 与 Web Audio。3D 模板通过 import map 引入 jsDelivr 的 Three.js 0.187.0，并以 papercraft/ 映射 assets/。运行时依赖 CDN 网络和浏览器 WebGL；没有数据库、服务器业务层或打包依赖树。

依赖方向：HTML → scene.js → harness.js（2D 为 harness-2d.js）→ assets/lib。scene 定义具体世界，harness 管理渲染、镜头、输入、时钟及捕获接口。examples 提供参考作品，非业务服务。

- paperkit-2d：轮廓、纸片和分层印刷。
- paperkit-3d：纸材质、厚度、铰链结构、平台、阴影与微缩镜头。
- paper-motion：弹簧、风摆、路径、时钟和连续性检查。
- paper-sound / paper-music：程序化音效和音乐。
- paper-life：天气、生物和环境动效。

Python capture.py 启动 HTTP 服务，通过 Playwright 驱动浏览器渲染，视频通过 FFmpeg 编码。measure.py 使用 NumPy/Pillow 测量输出；extract_cutouts.py 拆分抠图。tests/unit.mjs 验证无浏览器模块；cutouts.py 验证图像拆分；browser.py 验证真实渲染、色彩、影片和音频。
