# 初始化报告

日期：2026-12-01（Asia/Shanghai）。

个人 Fork：https://github.com/chenyangw09-ctrl/papercraft 。GitHub 已确认 fork=true、parent=xikhar/papercraft、has_issues=true、默认分支 main。origin 和 upstream 分别为个人与原始仓库 HTTPS 地址。

本地路径：C:\Users\wangchenyang1\Documents\ChatGPT\papercraft。
Git 2.45.1、GitHub CLI 2.103.3；系统凭据中 chenyangw09-ctrl 授权有效。沙箱内凭据不可访问时曾报 invalid，系统上下文复查成功，无需重新登录。

分支：main 跟踪 origin/main；codex/project-initialization 为初始化成果分支，关联 Issue #1。原始 LICENSE、版权及提交历史保留，未修改任何原有业务文件。

技术栈与启动命令见 architecture.md 和 development-guide.md。Python 3.12 项目虚拟环境已安装 numpy 2.5.5、Pillow 13.0.0、Playwright 1.65.2。Node v24.22.3 可用。

验证：
- node tests/unit.mjs：17/17 通过。
- python -I -B tests/cutouts.py：28/28 通过。
- 原始 capture.py 在真实浏览器成功构建 3D 示例，425 个纸片，1600×900 静帧，构建约 5.1 秒；角色静止和行走未检测到卡片穿插，无报告的页面错误。
- 完整 tests/browser.py：未执行测试主体，前置检查报告 ffmpeg 不在 PATH。音视频、全套光照和格式回归尚未验证；不将静帧通过等同于完整测试通过。

遗留：完整音视频回归需要安装 FFmpeg/ffprobe；3D 模板依赖外部 Three.js CDN；Node 的模块类型提示为上游现状，本次保持原样。用户验收及 PR 合并尚待进行，Issue 保持打开。
