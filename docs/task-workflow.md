# Issues、分支、PR 与验收

1. 用户提出需求；ChatGPT 研究方案并创建 Issue，包含背景、目标、范围、非目标、验收条件、风险及测试计划。
2. Codex 阅读 Issue 和 AGENTS.md，检查工作区及相关代码，从 origin/main 创建 codex/<issue>-<topic> 分支。
3. 在授权范围内实施，执行适用测试，记录失败与未测试事项。提交信息引用 Issue。
4. 推送个人仓库分支并建立 PR，包含问题、最终变更、验证证据、风险和 `Refs #N`。
5. ChatGPT 审查正确性、范围、测试和许可证保留情况；Codex 处理审查意见。
6. 每次完成在 Issue 更新执行结果、修改文件、测试结果、遗留问题及 PR 链接。等待验收期间 Issue 保持打开。
7. 用户最终验收。仅在用户明确授权合并后执行合并；验收通过且交付完成后才能关闭 Issue。

初始化任务为 #1，分支 codex/project-initialization。文档提交不代表用户已经验收；不使用 Closes/Fixes 自动关闭该任务。
