# 医疗级冷链设备监控系统

![C++](https://img.shields.io/badge/c++-17-%2300599C?style=flat&logo=c%2B%2B&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-6.5.3-%2341CD52?style=flat&logo=qt&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-Build%20System-%23008FBA?style=flat&logo=cmake&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-%23003B57?style=flat&logo=sqlite&logoColor=white)

## 📌 项目背景 | Background

在医疗领域，疫苗、血液及特定生物制品对储存环境的温湿度有着极度严苛的要求。温湿度超限可能导致生物制品失效，甚至引发医疗事故。

本项目是一个专为医疗冷链设备（如疫苗冷藏箱、血液冷藏柜）研发的 **PC 端 HMI（人机交互）上位机系统**，基于 **STM32 单片机构建简易设备侧**，完成真实串口通信链路联调与协议交互验证。系统向下支持双模通信（串口/TCP）采集设备数据，向上提供实时的状态监控、参数配置、异常告警拦截，并构建了基于 SQLite 的完整"监控-告警-追溯"数据闭环。

## 🏗️ 架构设计 | Architecture

系统采用**三层解耦与多线程架构**，彻底解决高频数据吞吐下的 UI 卡顿问题：

* **UI 渲染线程 (主线程)**：负责界面交互与 `QCustomPlot` 实时曲线绘制。采用**主动降采样抓取**策略（50ms 固定节拍），避免高频数据刷新阻塞事件循环。
* **通信与解析线程 (Worker Thread 1)**：封装 `CommWorker` 与 `ProtocolParser`。负责底层的 TCP/串口异步读写，并通过**环形缓冲区 (Ring Buffer, 64KB)** 解决粘包、半包及脏数据问题。
* **持久化线程 (Worker Thread 2)**：独立负责 SQLite 数据库的慢速 I/O 操作，批量事务写入，避免阻塞主线程。

*(业务数据流转模型：原始 Hex 字节流 ↔ Frame 结构 ↔ DeviceData/ConfigData 业务结构体)*

## ✨ 核心特性 | Key Features

* 🔌 **双模通信与容错机制**：支持 Serial Port 与 TCP Socket 热切换。内置看门狗（Watchdog）机制，实现通信超时检测（2s）与最大 5 次的自动断线重连。
* 📊 **实时监控与智能降流**：动态展示温湿度与设备状态（压缩机/箱门），温湿度曲线 60s 滚动窗口平滑无卡顿。报警时 LCD 数字颜色由绿变红。
* ⚙️ **远程双向控制**：支持目标温湿度及上下限报警阈值的读取与一键下发；支持强制化霜、远程消音等硬件指令。
* 💾 **智能审计与数据追溯**：

  * **环境数据表 (`env_history`)**：采用 1s 定时降采样策略写入，大幅缩减无效 I/O。
  * **事件日志表 (`event_logs`)**：采用状态突变检测策略，精准记录箱门开闭、系统报警等突发事件。
  * 支持基于时间区间的海量数据毫秒级检索，及一键导出医疗合规的 CSV 报表（UTF-8 BOM，兼容 Excel）。
* 🛡️ **工程化与健壮性**：

  * 支持 INFO / WARNING / DEBUG / ERROR 四级日志追踪，支持原始 Hex 报文展示，日志 1000 行自动截断。
  * 基于 `QSettings` 的通信参数记忆化配置（端口/波特率/IP/窗口几何自动持久化）。
  * 采用 `QTest` 框架完成协议解析层的 12 项单元测试（覆盖脏数据、粘包、断包、环形缓冲区跨边界场景）。

## 📊 性能验证 | Performance

> 测试环境：Windows 11, Qt 6.5.3 MSVC2019, i5-12400F, 虚拟串口 (XCOM 模拟下位机)
> 测试条件：115200bps, 13 字节/帧, 持续 1.5 小时

| 指标 | 实测值 | 说明 |
|------|--------|------|
| **协议解析速率** | **64 帧/秒** | 5 秒窗口内抖动 ≤ ±2 帧，0 丢帧 |
| **CPU 占用** | **< 2%**（波动 1-3%） | 含 UI 刷新 + 协议解析 + 数据库写盘 |
| **内存占用** | **~30 MB**（稳定） | 启动 24.8MB，峰值 36MB 仅出现在历史曲线渲染时 |
| **数据库写入** | 1 条/秒（降采样） | 30 分钟 1801 条，1.5 小时 ~5400 条无异常 |
| **历史查询响应** | < 1s | 30 分钟区间 1801 条数据曲线渲染 |

> 注：64 帧/秒为虚拟串口发送端瓶颈（Windows 定时器粒度 ~15.6ms + 115200bps 线速限制），非本系统处理上限。实际冷链场景中设备上报频率通常为 1-10Hz，处理能力远超场景需求。TCP 通信链路已通过 NetAssist 工具验证，核心处理流水线（协议解析 / UI 刷新 / 数据库写入）与串口模式共用同一代码路径。

## 📜 自定义通信协议 | Custom Protocol

底层采用轻量级、高可靠的自定义二进制协议进行交互：

|帧头 (2 Bytes)|功能码 (1 Byte)|数据长度 (1 Byte)|负载数据 (Payload)|校验和 (1 Byte)|帧尾 (1 Byte)|
|:-:|:-:|:-:|:-:|:-:|:-:|
|`0xAA 0x55`|`0x01` / `0x10` / ...|`0x00 ~ 0xFF`|`DeviceData` / `ConfigData`/ ...|`Sum Check`|`0xFF`|

## 下位机联调与协议验证（STM32）

基于 STM32F429（正点原子开发板）构建简易下位机系统，通过串口与上位机完成数据交互闭环验证。
* 实现温湿度采集（DHT11）并通过串口周期上报，上位机完成协议解析与实时显示
* 设计并实现双向指令交互流程：
  * 上位机下发"读取参数"指令，下位机返回当前配置
  * 上位机下发"参数配置"指令，下位机更新参数并返回 ACK
* 实现基础控制链路：
  * 湿度越界触发 LED 告警
  * 上位机远程下发消音指令控制设备状态
* 通过 LCD 显示本地状态与指令响应，辅助验证通信链路正确性

## 📸 系统截图 | Screenshots

|实时监控大屏|参数配置与指令下发|
|:-:|:-:|
|![实时监控](https://github.com/mojimojimo/MyIndustrialHMI/blob/master/images/realtime.png?raw=true)|![参数配置](https://github.com/mojimojimo/MyIndustrialHMI/blob/master/images/config.png?raw=true)|
|**历史追溯与 CSV 导出**|**原始报文与分级日志**|
|![历史数据](https://github.com/mojimojimo/MyIndustrialHMI/blob/master/images/history.png?raw=true)|![分级日志](https://github.com/mojimojimo/MyIndustrialHMI/blob/master/images/logs.png?raw=true)|
