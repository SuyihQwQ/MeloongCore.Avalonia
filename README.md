# MeloongCore.Avalonia

[Meloong-Git/MeloongCore](https://github.com/Meloong-Git/MeloongCore) 的项目专用 fork，供
[PCL.Avalonia](https://github.com/SuyihQwQ/PCL.Avalonia) 使用。

- 上游基线：`pcl-dev` 分支，commit `1734236`
- 目标框架：**net10.0**（上游为 netstandard2.0 / .NET Framework 4.8）
- 只构建 `Shared/`（非 WPF 基础库）；`Wpf/`、`Tests/` 保留但不参与 PCL.Avalonia 的构建

## 分支

| 分支 | 用途 |
| --- | --- |
| `avalonia` | 本 fork 的开发分支，PCL.Avalonia 的子模块指向这里 |
| `master` / `pcl-dev` | 与上游保持一致，仅用于对比与合并上游更新 |

## 目录

| 路径 | 说明 |
| --- | --- |
| `Shared/` | 实际参与构建的基础库（`MeloongCore.Shared.csproj`，程序集名 `MeloongCore`） |
| `Wpf/` | 上游的 WPF 部分，保留备查，不参与构建 |
| `Tests/` | 上游测试工程（net48 + WPF），在 .NET 10 / Linux 上无法构建，PCL.Avalonia 的回归测试在 `PCL.Tests/` |

## 构建

```bash
dotnet build Shared/MeloongCore.Shared.csproj
```

`Shared/` 的编译单元带有 `// SPDX-License-Identifier: Apache-2.0` 头；PCL.Avalonia 侧通过
`ProjectReference` 引用该工程。

## 相对上游的修改

完整的逐文件比对见 PCL.Avalonia 仓库的 `.agents/meloongcore-upstream-diff.md`，摘要：

**构建与许可**：`MeloongCore.csproj` → `MeloongCore.Shared.csproj`（去掉 WPF）、netstandard2.0 → net10.0、
源文件加 SPDX 头、新增 `NOTICE`。

**跨平台适配（必要）**

- `PathUtils`：同时识别 `/` 与 `\`；非 Windows 下 `ForCompare` / `ForApi` / `IsParentOf` 按平台分隔符处理
- `RegistryUtils`：非 Windows 全部返回空值并记日志（PCL 用 `Registry.ini` 替代）
- `FileUtils`：嵌入资源按 `/`、`\` 两种写法回退查找；回收站删除在非 Windows 抛 `PlatformNotSupportedException`
- `WebExtensions`：`HttpRequestMessage.Properties` → `Options`（.NET 5+ 变更）

**为 PCL.Avalonia 做的行为修正**

- `Config.JsonConfigProvider.GetShared`：同一路径共享配置实例，避免同版本多实例各持过期缓存
- `FileUtils.IsAvailable`：文件不存在视为可用（调用方只用于判断“是否被占用”）
- `StringUtils`：时长格式改用 `TotalHours`，避免 36 小时显示成 12 小时
- `ValueRange.GetHashCode`：显式 null 检查
- `CryptographyUtils.EcdsaVerify`：保持上游“按实际数组长度”的验签实现（曾一度回退为硬编码长度，已修正）

## 同步上游

```bash
git remote add upstream https://github.com/Meloong-Git/MeloongCore.git  # 首次需要
git fetch upstream
git checkout avalonia
git merge upstream/pcl-dev      # 或 cherry-pick 需要的提交
dotnet build Shared/MeloongCore.Shared.csproj
```

> 不要在 GitHub 网页对 `avalonia` 分支点「Sync fork」：上游没有同名分支，GitHub 会退化成把
> `master` 合并进来（`master` 与 `pcl-dev` 已分叉，会带进 WPF / net48 的内容）。
> 需要网页同步时，把 fork 的默认分支改成 `pcl-dev` 并在该分支上同步，详见 `UPSTREAM.md`。

合并后：

1. 更新 `UPSTREAM.md` 里的基线提交与修改说明；
2. 回到 PCL.Avalonia 更新子模块指针并跑全量 `dotnet test`；
3. 确认没有丢失上游的修复类提交（例如 ECDSA 验签那次）。

## 许可

本 fork 保留上游 Apache License 2.0（见 `LICENSE.txt`），对共享代码的修改同样以 Apache-2.0 发布。
PCL.Avalonia 中来自 PCL 的派生代码（`PCL/`、`PCLCS/`）不受本仓库许可影响，见其 `LICENCE`。
