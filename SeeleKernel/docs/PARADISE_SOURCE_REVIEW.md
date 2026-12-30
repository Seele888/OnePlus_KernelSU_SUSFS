# Paradise 源码初步审查记录

> 状态：只读源码审查记录；不是移植补丁，也不代表已完成 Linux 6.6.89 编译验证。
> 审查对象：Guizzk1/ZenKernel-GKI-Builder 的 .github/actions/paradise/kernel-common。
> 目标平台：OnePlus Ace 5 Ultra（PLC110）/ MT6991 / Android 15 / Linux 6.6.89。

## 1. 审查目的与边界

本记录用于判断 Paradise 代码的组成、接口性质和后续工程风险，为 SeeleKernel 独立工作区规划提供依据。

本阶段不修改仓库现有的 .github/、configs/、scripts/ 构建流程，也不复制 Paradise 源码到本仓库。

不纳入后续实现的范围包括：隐蔽通信入口、隐藏或规避检测机制、未经授权的跨进程内存读写、对其他进程寄存器或执行流的隐蔽操控，以及可用于作弊或绕过应用安全边界的功能。

## 2. Paradise 目录组成

上游目录中可见的主要文件包括：

- kernel/paradise/Makefile
- zen_common.h、zen_compat.c、zen_core.c
- zen_gyro.c、zen_hwbp.c、zen_ipi.c、zen_mtk_ovl.c
- zen_proc.c、zen_ptebp.c、zen_tls.c、zen_touch.c、zen_udp.c
- include/uapi/linux/paradise_uapi.h

上游 action 将 Paradise 目录复制到内核树的 kernel/paradise，并通过 obj-y 将其编入内核。这只能说明上游采用了内建编译方式，不能证明其中每个功能都适合目标设备或目标内核版本。

## 3. 功能类别与初步处置

| 文件/组件 | 从源码可见的职责 | SeeleKernel 初步处置 |
|---|---|---|
| zen_core.c | 通过内核探针及系统调用路径提供内部通信入口 | 不移植隐蔽入口或其控制通道 |
| zen_proc.c | 进程枚举、进程信息查询、模块基址查询及远程内存访问 | 不移植跨进程内存读写功能 |
| zen_touch.c | 查找输入设备并向多点触摸输入设备注入事件 | 不直接移植；如有合法设备测试需求，另行设计标准、显式授权的测试接口 |
| zen_gyro.c | 在传感器数据发送路径上修改陀螺仪数据 | 不移植对应用传感器数据的透明拦截/篡改 |
| zen_hwbp.c | 硬件断点及相关寄存器状态处理 | 不纳入本项目实现范围 |
| zen_ptebp.c | 执行断点、寄存器记录及坐标采样 | 不纳入本项目实现范围 |
| zen_ipi.c | 跨 CPU / 线程寄存器相关操作 | 不纳入本项目实现范围 |
| zen_udp.c | 通过内核探针捕获 UDP 接收数据并缓存 | 不直接移植；网络观测优先采用标准、可审计且受权限控制的内核接口 |
| zen_tls.c | 进程指针认证密钥相关访问 | 不纳入本项目实现范围 |
| zen_mtk_ovl.c | MediaTek 显示相关适配代码 | 需核实实际实现、目标符号及平台依赖，不能仅凭文件名判断 |
| zen_compat.c | 兼容性辅助代码 | 需逐项确认调用方，不能脱离原模块单独移植 |
| zen_common.h | Paradise 内部公共声明及数据结构 | 与原接口耦合，不作为独立驱动头文件直接复用 |
| paradise_uapi.h | 用户态与内核态之间的 Paradise 专用 ABI 定义 | 不引入原隐蔽接口 ABI；合规需求另行设计公开、最小权限 ABI |

## 4. 目标内核适配风险

Paradise 上游构建 action 面向其自身的 GKI 构建环境。目标项目使用 OnePlus MT6991 Android 15 / Linux 6.6.89 内核，两者构建环境和内核接口不能假定相同。

后续若开发独立、合规的驱动，应逐项检查：

1. 目标内核实际存在的头文件、结构体成员和导出符号。
2. 目标设备的设备树、平台驱动和硬件资源描述。
3. Kconfig 依赖及 Makefile 编译入口。
4. Android SELinux 策略、设备节点权限和调用者身份验证。
5. 内核配置、编译器版本、LTO/BTF 等构建约束。
6. 启动稳定性、资源释放、并发访问和异常路径。

仅凭 Paradise 在其他内核上可以编译，不能推断它能在 MT6991 Linux 6.6.89 上直接编译或正常运行。

## 5. SeeleKernel 建议开发结构

```text
SeeleKernel/
├── drivers/
├── include/
├── patches/
├── scripts/
├── configs/
├── docs/
│   └── PARADISE_SOURCE_REVIEW.md
└── README.md
```

建议先将 docs/ 用于审查记录和接口设计说明。只有确定具体的标准驱动需求、硬件依赖和安全边界后，再在 drivers/ 中新增实现。

## 6. 当前结论

- Paradise 是一组功能耦合的内核扩展，不是可以整体复制的普通硬件驱动包。
- 其上游集成方式采用内核内建编译，但“内建”本身不代表功能安全、兼容或适合 PLC110。
- 本项目不移植隐蔽入口、规避检测、跨进程内存操控和隐蔽寄存器/断点能力。
- 触摸、传感器及网络相关部分也不应直接复制；如存在正当需求，应按 Linux/Android 标准接口重新设计，并加入明确授权和访问控制。
- 本文档仅记录初步源码审查结果，尚未完成对目标内核每个符号的逐项兼容性验证，也未进行构建测试。

## 7. 下一步

1. 确认真正需要的、面向设备自身硬件的标准驱动功能。
2. 对照 MT6991 Linux 6.6.89 源码核实硬件和内核接口。
3. 形成独立驱动设计与 Kconfig 方案。
4. 先在 SeeleKernel/ 内维护源码和部署脚本；接入原有 Actions 前单独审核。