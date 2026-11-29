# 上游同步记录

- 上游仓库：https://github.com/Meloong-Git/MeloongCore
- 基线分支/提交：`pcl-dev` / `1734236`
- 本 fork 默认开发分支：`avalonia`（基于 `upstream/pcl-dev`）

## 本 fork 的本地修改（相对上游）

- 仅保留 `Shared/` 非 WPF 基础库；`Wpf/` 目录保留但不参与 PCL.Avalonia 构建（可忽略）。
- `Shared/` 内容：裁剪并适配 PCL.Avalonia 所需的 Config/Logger/PathUtils/FileUtils/Worker/扩展方法等。
- 目标框架：net10.0（上游为 netstandard2.0）。
- `Shared/General/Config.cs`：`JsonConfigProvider` 增加同路径共享实例（`GetShared`），供 PCL.Avalonia 单实例设置使用。
- 其余修改见 `git log upstream/master..avalonia`。

## 同步检查清单

1. `git fetch upstream && git log --oneline upstream/pcl-dev..avalonia` 检查冲突风险；
2. 合并/摘取上游改动后 `dotnet build Shared/MeloongCore.Shared.csproj`；
3. 回到 PCL.Avalonia 更新子模块并跑全量 `dotnet test`；
4. 更新本文件的基线提交与修改说明。

## 用 GitHub 网页的「Sync fork」怎么办

**结论：不要在 `avalonia` 分支上点 Sync fork。**

GitHub 的 Sync fork 只认「与当前分支同名的上游分支」；`avalonia` 在上游不存在，于是它会退化成
**把上游默认分支 `master` 合并进来**（2026-11-29 的 `e8d8f3d Merge branch 'Meloong-Git:master' into avalonia`
就是这样产生的）。`master` 与 `pcl-dev` 已经分叉（`master` 有 2 个 `pcl-dev` 没有的提交，`pcl-dev`
有 4 个 `master` 没有的），把 `master` 合进来会把 WPF / net48 时代的内容带进 `avalonia`。

如果确实想用网页同步，按下面配置：

1. 把 fork 的**默认分支**改为 `pcl-dev`（仓库 Settings → General → Default branch）。
2. 只在该 `pcl-dev` 分支页面点 **Sync fork** —— 它等价于
   `git fetch upstream && git merge upstream/pcl-dev`，只更新镜像分支。
3. `pcl-dev` 保持与上游一致，**不要**在上面提交本 fork 的改动。
4. `avalonia` 分支只通过命令行合并：`git merge upstream/pcl-dev`（或先合并本地的 `pcl-dev`）。

推荐的做法还是完全不用 Sync fork，直接用命令行（本仓库已配置 `upstream` remote）：

```bash
git fetch upstream
git log --oneline HEAD..upstream/pcl-dev      # 看上游有哪些新提交
git merge upstream/pcl-dev
dotnet build Shared/MeloongCore.Shared.csproj
```

### 误点了 Sync fork 之后

```bash
git log --oneline --merges -3                 # 找到 Merge branch 'Meloong-Git:master' 那一笔
git diff --stat <合并提交>^1 <合并提交>        # 看它实际改了什么（可能为空）
git revert -m 1 <合并提交>                    # 保留历史地撤销
# 或者：git reset --hard <合并提交>^1 然后 git push --force-with-lease
```

撤销后确认 `dotnet build Shared/MeloongCore.Shared.csproj` 与 PCL.Avalonia 的
`dotnet test PCL.Tests/PCL.Tests.csproj` 都通过，再更新 PCL 仓库的子模块指针。
