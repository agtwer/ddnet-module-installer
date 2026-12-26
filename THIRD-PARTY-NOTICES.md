# 第三方声明 / Third-Party Notices

`ddnet-module-installer` 本仓库中自行编写的安装器源码以 MIT 许可发布，见 [LICENSE](LICENSE)。本仓库不分发下列第三方项目的源代码或二进制，但程序在运行时会拉取、调用或组装它们；使用与分发相关产物时请遵守各自的许可。

## DDNet

- 用途：按用户选择的来源与版本，从 `https://github.com/ddnet/ddnet`（或其镜像）拉取源码，套用模块补丁并编译出客户端。
- 许可：DDNet 使用 zlib 风格的宽松许可（<https://github.com/ddnet/ddnet/blob/master/license.txt>）：允许使用、修改与再分发，但不得歪曲软件来源、不得声称原版是自写的；修改过的源码版本必须明确标明为修改版、不得冒充原版；许可声明不得从任何源码分发中移除。
- 由本安装器编译出的客户端属于 **DDNet 的修改衍生作品**，不是原创独立软件；分发该客户端时应保留 DDNet 的版权与许可声明，并清楚标注所做的修改。
- 本项目与 DDNet 官方及其贡献者没有隶属、合作或背书关系。

## FFmpeg（BtbN FFmpeg-Builds，GPL 构建）

- 用途：模块声明需要时，从 `https://github.com/BtbN/FFmpeg-Builds/releases/download/latest/ffmpeg-n8.1-latest-win64-gpl-shared-8.1.zip` 下载并解压随客户端使用。
- 许可：FFmpeg 以 LGPL v2.1+ 为基础许可，但启用了 GPL 组件时整体按 GPL 分发；上述 `win64-gpl-shared` 构建即为 GPL 构建。FFmpeg 的版权归 FFmpeg 作者与贡献者所有。**如果你分发组装后包含这些 FFmpeg DLL 的客户端目录，需按 GPL 履行相应义务**（随附许可证、提供或书面提供 Corresponding Source 等）。本项目只下载该构建，不在仓库中分发其二进制。

## 其它说明

- 多线程分段下载（HTTP Range 分段、断点重试）为本项目用 WinInet 自行实现，仅借鉴通用实现思路，不包含第三方下载器代码。
- 安装器自身的编译只依赖 Windows 系统库（`wininet`、`comctl32`、`shell32`、`ole32`、`user32`、`gdi32`），仓库内没有捆绑第三方源码库。
