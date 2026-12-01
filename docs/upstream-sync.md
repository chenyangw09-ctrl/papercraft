# 上游同步规范

origin 指向个人 Fork；upstream 指向 xikhar/papercraft。不得向 upstream 推送。

先保证工作区干净，检查并保留用户修改，然后：

```powershell
git fetch origin
git fetch upstream
git log --oneline origin/main..upstream/main
git diff --stat origin/main upstream/main
```

创建同步 Issue，记录目标提交与影响，再从 origin/main 新建 codex/<issue>-upstream-sync 分支，执行 git merge upstream/main。冲突逐项审查，不机械覆盖个人协作文档或上游许可证。运行适用测试，提交 PR 说明上游变化、冲突决策和验证结果。未经用户授权不得合并到 main。

保留 MIT 许可证、版权和原始提交祖先；不使用 squash 导入上游、不强推共享分支、不改写历史。同步失败保留诊断，必要时在确认工作区状态后 git merge --abort。
