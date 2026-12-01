# 开发与运行

在仓库根目录执行 PowerShell 命令。静态模板不需要 npm install。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install numpy pillow playwright
.\.venv\Scripts\python.exe -m playwright install chromium
.\.venv\Scripts\python.exe -m http.server 8000 --bind 127.0.0.1 -d skills/papercraft/assets
```

访问 http://127.0.0.1:8000/templates/popup-3d/ 或 http://127.0.0.1:8000/templates/popup-2d/ 。结构示例为 /templates/popup-3d/structures.html。WASD/方向键行走；3D 点击折叠、拖动观察，?still 固定总览。Ctrl+C 停止服务。Three.js 通过 CDN 加载，离线不能保证 3D 启动。

```powershell
node tests/unit.mjs
.\.venv\Scripts\python.exe -I -B tests/cutouts.py
.\.venv\Scripts\python.exe -I -B tests/browser.py
```

完整 browser.py 额外要求 ffmpeg 和 ffprobe 在 PATH 中，即使只选择 pages 也会先检查它们。单独静帧可运行：

```powershell
.\.venv\Scripts\python.exe skills/papercraft/scripts/capture.py skills/papercraft/assets overview --page templates/popup-3d/index.html --out .local-validation/3d
```

本地 .venv 和 .local-validation 应加入 .git/info/exclude，不提交依赖及截图。上游未提供 Python 版本锁；初始化使用 Python 3.12 和 Node 24。Node 可能报告 MODULE_TYPELESS_PACKAGE_JSON，17 项单测仍通过；本次不为消除警告改动原始工程。

实际初始化结果见 docs/initialization-report.md。
