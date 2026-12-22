# Windows 0.12.0 源码与构建

[下载 Windows 源码包](https://github.com/Aestate/360-Reality-Audio-Windows/releases/download/v0.12.0/UpmixStudio-0.12.0-windows-source.zip) · [返回首页](README.md)

源码包对应 0.12.0 的 Sony 单核心 Windows 研究预览版，包含完整 Windows 工程及编译所需的数据。包内 `SOURCE-MANIFEST.json` 记录每个源码和数据文件的 SHA-256。GitHub 自动生成的「Source code」附件只打包仓库当前文件，请下载这里单独提供的 `windows-source.zip`。

| 目录 | 内容及来源 |
| --- | --- |
| `source/endpoint-apo` | Windows APO、重采样、多声道渲染、G1 融合与控制协议 |
| `source/endpoint-apo/tray` | 设备枚举、通用输出绑定、Windows 10/11 注册差异、签名校验、安装和卸载还原、输出验证 |
| `source/endpoint-apo/tray/winui` | WinUI 3 窗口、托盘、播放设备选择、场景管理和状态显示 |
| `source/native-upmix` | 参考处理的 x64 C++ 静态转译、状态及相关运行代码 |
| `source/cinema-reference/upl-native` | 参考输出后处理的 x64 C++ 静态转译及状态数据 |
| `source/tools` | 独立构建、打包及离线 DSP 回归脚本 |

## 来源说明

处理核心中的 `generated_dsp.cpp`、`generated_cinema.cpp`、`generated_upl.cpp` 是参考二进制的静态转译结果，部分源码保留指令地址与注释。`native_snapshot.h`、`cinema-seed.bin`、`upl-music-seed.bin`、`upl-seed.bin`、`ears.bin` 及方向响应包含处理所需的参考状态、参数或声学数据。它们随 Windows x64 程序参与计算，不能将这一部分称为独立创作或净室实现。

Windows 宿主、设备管理、WinUI、G1 融合和测试代码由本研究工程实现。公开源码不代表已经取得整个工程中第三方内容的再许可权限，因此这里未给全包套用 MIT、Apache 等开源许可证。本项目的研究用途说明也不替代第三方授权。

## 原生核心构建

在 Windows x64 上安装 Visual Studio C++ x64 构建工具和 Windows SDK。默认构建及离线测试无需管理员权限。解压后在包的根目录运行以下命令。

~~~powershell
pwsh -File .\source\Build-Windows.ps1
python .\source\tools\verify-dsp.py
~~~

`Build-Windows.ps1` 通过 `vswhere.exe` 定位 Visual Studio，也可通过 `-VcVars` 指定 `vcvars64.bat`。输出位于 `source/out/native`，包括未签名 APO、DSP 测试 DLL、音频桥接 DLL 和离线验证工具。Python 测试使用标准库，无需额外安装音频库。

默认脚本执行 APO 接口、采样率与多声道测试、设备绑定和还原的内存模型测试、实际输出验证器的离线测试。它不会安装驱动、向设备播放声音或改变证书信任。

## 构建可安装的 WinUI 包

另需 .NET 8 SDK、Windows Driver Kit 及具有代码签名用途的有效证书。将你自己的签名证书放在当前用户的 `My` 证书库后，运行以下命令，并将占位文字换为其指纹。

~~~powershell
pwsh -File .\source\Build-Windows.ps1 -Bundle -SigningCertificateThumbprint '你的代码签名证书指纹'
~~~

可通过 `-DotNet` 指定 `dotnet.exe`，通过 `-PackageSource` 指定 NuGet 源，或通过 `-WdkRoot`、`-WdkVersion` 指定 WDK。WinUI 使用 `Microsoft.WindowsAppSDK 1.8.260921001`，自包含构建会在还原阶段下载运行依赖。

打包脚本为新编译的 APO 重新生成 Windows 10 与 Windows 11 目录文件，再用所选证书签名并嵌入管理助手。签名私钥始终留在本机，包内只嵌入公开证书。编译本身不会将证书加入受信任根或发布者，也不会安装驱动。首次绑定时的安装影响见首页。

## 本次核对范围

从独立源码目录重新编译原生 APO、DSP、音频桥接和输出验证工具。APO 三种接口路径、绑定还原内存模型和验证器离线测试通过。48 kHz 合成立体声的三场景、响度匹配开关共六组测试，与 0.12.0 参考测试 DLL 逐样本一致，137 帧与 480 帧分块输出也一致，关闭时原声直通。

管理助手与 WinUI 另外使用已发布版的签名驱动载荷进行编译核对。重新生成并签署新驱动包的流程未在本次安装验证。发布的 EXE 保持原文件，源码补充没有升级现用驱动。

本次测试未进行跨系统实机安装与卸载，也未重测真实游戏定位或耳机听感。它验证所列软件路径，不构成所有设备兼容或免重启承诺。
