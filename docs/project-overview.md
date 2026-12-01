# 项目概况

- 个人仓库：https://github.com/chenyangw09-ctrl/papercraft
- 上游：https://github.com/xikhar/papercraft
- 本地：`C:\Users\wangchenyang1\Documents\ChatGPT\papercraft`
- 许可证：MIT，Copyright (c) 2026 Shikhar；原文件保持不变。
- 初始化基线：`30e9aaff8aa244e2237f3ea8921952dcd2e8cda8`，上游 0.7.0 提交。

这是 Agent Skills 纸艺风格资源库，包含方法文档、JavaScript 引擎工具、2D/3D 示例和 Python 渲染工具；不是具有后端服务或 npm 构建流程的独立产品应用。根目录没有 package.json。

原有目录：skills/papercraft/SKILL.md 为技能入口；references 为设计参考；assets/lib 为复用库；assets/examples 为示例；assets/templates 为浏览器模板；assets/gallery 为画廊；scripts 为截图、测量、纹理与抠图脚本；tests 为原始测试。初始化只新增协作和项目文档。

本地原先只有无提交的 .git；通过 fetch 和 checkout 取回 Fork 完整历史，没有覆盖已有项目文件。main 跟踪 origin/main；初始化成果提交在独立分支，等待用户验收。
