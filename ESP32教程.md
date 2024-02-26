# 1. 概述

ESP32-C3 SoC 芯片支持以下功能：

- 2.4 GHz Wi-Fi
- 低功耗蓝牙
- 高性能 32 位 RISC-V 单核处理器
- 多种外设
- 内置安全硬件

ESP32-C3 采用 40 nm 工艺制成，具有最佳的功耗性能、射频性能、稳定性、通用性和可靠性，适用于各种应用场景和不同功耗需求。

此芯片由乐鑫公司开发。

# 2. 准备工作

硬件：

- 一款 ESP32-C3 开发板
- USB 数据线 (A 转 Micro-B)
- 电脑（Windows、Linux 或 MacOS）

> [!NOTE]  
> 目前一些开发板使用的是 USB Type C 接口。请确保使用合适的数据线来连接开发板！

软件：

如需在 ESP32-C3 上使用 ESP-IDF，请安装以下软件：

- 设置 **工具链**，用于编译 ESP32-C3 代码；
- 编译构建工具 —— CMake 和 Ninja 编译构建工具，用于编译 ESP32-C3 应用程序；
- 获取 ESP-IDF 软件开发框架。该框架已经基本包含 ESP32-C3 使用的 API（软件库和源代码）和运行 **工具链** 的脚本；

# 3. 安装开发工具ESP-IDF

ESP-IDF 需要安装一些必备工具，才能围绕 ESP32-C3 构建固件，包括 Python、Git、交叉编译器、CMake 和 Ninja 编译工具等。

在本入门指南中，我们通过 **命令提示符** 进行有关操作。

> [!WARNING]
> 限定条件： 
> - 请注意 ESP-IDF 和 ESP-IDF 工具的安装路径不能超过 90 个字符，安装路径过长可能会导致构建失败。
> - Python 或 ESP-IDF 的安装路径中一定不能包含空格或括号。
> - 除非操作系统配置为支持 Unicode UTF-8，否则 Python 或 ESP-IDF 的安装路径中也不能包括特殊字符（非 ASCII 码字符）
>
> 系统管理员可以通过如下方式将操作系统配置为支持 Unicode UTF-8：控制面板-更改日期、时间或数字格式-管理选项卡-更改系统地域-勾选选项 “Beta：使用 Unicode UTF-8 支持全球语言”-点击确定-重启电脑。

## 3.1 离线安装ESP-IDF

通过[链接](https://dl.espressif.com/dl/esp-idf/?idf=4.4)选择离线安装包。

![](image/esp-idf-download-link.png)

## 3.2 安装内容

安装程序会安装以下组件：

- 内置的 Python
- 交叉编译器
- OpenOCD
- CMake 和 Ninja 编译工具
- ESP-IDF

安装程序允许将程序下载到现有的 ESP-IDF 目录。推荐将 ESP-IDF 下载到 `%userprofile%\Desktop\esp-idf` 目录下，其中 `%userprofile%` 代表家目录。

## 3.3 启动ESP-IDF环境

安装结束时，如果勾选了 `Run ESP-IDF PowerShell Environment` 或 `Run ESP-IDF Command Prompt (cmd.exe)`，安装程序会在选定的提示符窗口启动 ESP-IDF。

`Run ESP-IDF PowerShell Environment`：

<figure><img src="image/esp-idf-installer-screenshot-powershell.png"><figcaption>完成 ESP-IDF 工具安装向导时运行 Run ESP-IDF PowerShell Environment</figcaption></figure>