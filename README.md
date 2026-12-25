# Plain Craft Launcher 2.99.2.0 · DS 修复版

> 由 DeepSeek（DS）基于官方 [Plain Craft Launcher](https://github.com/Meloong-Git/PCL) **2.99.2.0** 源码修复，仅恢复「原版 Minecraft 下载 / 新装」功能。本仓库为第三方修复版，非官方版本。

## 修改说明

本仓库**只修改了一处源码**：

- `Plain Craft Launcher 2/Pages/PageDownload/PageDownloadInstall.xaml.vb` 的 `LoaderInit` 方法：
  - 官方 2.99.2.0 在非开发者构建下，把「原版游戏」页面的版本列表加载器替换成一个必然抛错（“PCL 不再提供 MC 下载功能”）的假加载器，导致原版 Minecraft 无法下载安装；
  - 本修复删除该假加载器分支，无条件接入真实的 `ModDownload.DlClientListLoader`，恢复原版 Minecraft 的版本列表、下载与安装。

其余源码与官方 2.99.2.0 完全一致，未改动任何其他功能、密钥、开发者门禁或安全逻辑。

## 下载

- 直接下载：[最新正式版.zip](./最新正式版.zip)（修复后的 `Plain Craft Launcher 2.exe`，版本 2.99.2.0）
- 或前往 [Releases](../../releases) 下载

## 构建

本仓库结构与官方一致：`MeloongCore` 为 Git 子模块，构建前需先初始化子模块，并执行 `dotnet restore PCLCS\PCLCS.csproj`，再以 Visual Studio MSBuild 构建 `Plain Craft Launcher 2\Plain Craft Launcher 2.vbproj`（Configuration=Release）。

密钥处理与官方开源仓库一致，使用 `PCL_MS_CLIENT_ID` / `PCL_CURSEFORGE_API_KEY` 环境变量占位；原版 MC 下载与离线登录不受影响，微软登录需自行设置环境变量。

## 版权声明

本仓库为第三方修复版，与官方项目及其作者无关联；源代码版权归原项目作者（Plain Craft Launcher / Meloong）所有。

**若原项目作者认为本仓库构成侵权，请告知，本人将立即删除本仓库及相应发布内容。**

---

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
