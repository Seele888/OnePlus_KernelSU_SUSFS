# SeeleKernel Driver Workspace

本目录用于集中管理 SeeleKernel 自定义驱动源码、构建接入脚本与适配说明，避免把实验性改动直接散落到仓库现有的构建脚本、设备配置或上游内核源码中。

## 目标平台

- Device: OnePlus Ace 5 Ultra (PLC110)
- SoC: MediaTek MT6991
- Android: 15 / ColorOS 15
- Kernel: Linux 6.6.89
- Build: 由仓库现有 GitHub Actions 与 AnyKernel3 流程完成

## 目录规划

```text
SeeleKernel/
├── drivers/       # 自定义驱动源码
├── include/       # 驱动私有头文件（如有）
├── patches/       # 对上游内核树的最小化接入补丁
├── scripts/       # 源码部署、配置检查与构建辅助脚本
├── configs/       # 驱动功能配置及适配说明
└── README.md
```

以上为规划结构；子目录将在对应源码和接入脚本准备好后创建。

## 接入原则

1. 上游内核源码通过现有 manifest 获取，不在本目录复制整棵内核树。
2. 自定义源码先在本目录独立维护，再由可重复执行的脚本部署到构建工作区。
3. 通过 Kconfig / Makefile 显式控制编译选项，先验证编译，再验证设备启动与功能。
4. 驱动接口应透明、文档化，并遵循 Android/Linux 权限与安全边界。
5. 每项改动独立提交，保留可回退的基线；默认不改变现有 AK3 打包流程。

## 当前状态

- [x] 创建独立驱动工作区
- [ ] 确认目标驱动源码与许可证
- [ ] 编写源码部署和 Kconfig / Makefile 接入
- [ ] 执行 PLC110 编译验证
- [ ] 设备启动与功能验证

