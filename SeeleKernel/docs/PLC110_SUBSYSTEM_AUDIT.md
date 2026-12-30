# PLC110 Target Kernel Subsystem Audit

> Status: read-only source-tree audit; no source or build integration changes were made.
> Device target: OnePlus Ace 5 Ultra / MT6991 / Android 15 / Linux 6.6.89.
> Source revisions are taken from the repository's C15 manifest on the SeeleKernel branch.

## 1. Exact source provenance

The device manifest is `manifests/c15/oneplus_ace5_ultra_v.xml`. It selects:

| Source repository | Branch | Commit |
|---|---|---|
| [android_kernel_oneplus_mt6991](https://github.com/OnePlusOSS/android_kernel_oneplus_mt6991/tree/oneplus/mt6991_v_15.0.2_ace5_ultra) | `oneplus/mt6991_v_15.0.2_ace5_ultra` | `dfafb3d50681153837aa4dabcd5b647afc990f07` |
| [android_kernel_modules_and_devicetree_oneplus_mt6991](https://github.com/OnePlusOSS/android_kernel_modules_and_devicetree_oneplus_mt6991/tree/oneplus/mt6991_v_15.0.2_ace5_ultra) | `oneplus/mt6991_v_15.0.2_ace5_ultra` | `76d6e1e5b8deb0bcd00355d7a9e68638a501d8bc` |

The device-modules repository contains the target's Linux 6.6 device modules and vendor driver sources. This is the correct source to inspect for MT6991-specific sensor and touch integration, rather than assuming the generic kernel tree contains all vendor drivers.

## 2. Existing MediaTek sensor stack

The target module source contains:

```text
kernel/kernel_device_modules-6.6/
└── drivers/misc/mediatek/sensor/1.0/
    ├── accelerometer/
    ├── gyroscope/
    │   ├── gyroscope.c
    │   ├── gyro_factory.c
    │   └── gyrohub/
    ├── sensorHub/
    ├── sensor_probe/
    ├── sensorfusion/
    ├── magnetometer/
    ├── alsps/
    └── ...
```

The directory Makefile selects the 1.0 sensor architecture and conditionally includes `sensorHub/`, `accelerometer/`, `gyroscope/`, `magnetometer/` and related components. The gyroscope Makefile includes the common gyroscope/factory code and a separate `gyrohub/` target controlled by kernel configuration.

This establishes that the target source already has a MediaTek sensor framework and gyroscope path. It does **not** by itself prove every sensor option is enabled in the final PLC110 build. The generated `.config` from the actual build must be checked before any claim about runtime availability.

Relevant source locations:
- [MediaTek sensor 1.0 Makefile](https://github.com/OnePlusOSS/android_kernel_modules_and_devicetree_oneplus_mt6991/blob/oneplus/mt6991_v_15.0.2_ace5_ultra/kernel/kernel_device_modules-6.6/drivers/misc/mediatek/sensor/1.0/Makefile)
- [Gyroscope Makefile](https://github.com/OnePlusOSS/android_kernel_modules_and_devicetree_oneplus_mt6991/blob/oneplus/mt6991_v_15.0.2_ace5_ultra/kernel/kernel_device_modules-6.6/drivers/misc/mediatek/sensor/1.0/gyroscope/Makefile)
- [GyroHub Makefile](https://github.com/OnePlusOSS/android_kernel_modules_and_devicetree_oneplus_mt6991/blob/oneplus/mt6991_v_15.0.2_ace5_ultra/kernel/kernel_device_modules-6.6/drivers/misc/mediatek/sensor/1.0/gyroscope/gyrohub/Makefile)

## 3. What Zen's gyro component actually does

ZenKernel's `zen_gyro.c` is not a hardware gyroscope driver. Its source describes a kprobe on `__arm64_sys_sendto` and modifies X/Y values in outgoing Android sensor-event batches before they are copied to the socket.

That is transparent alteration of sensor data delivered to applications, not reading data from the physical sensor. SeeleKernel will not port that interception or value-modification behaviour.

For legitimate sensor diagnostics, the appropriate path is to inspect and use the existing MediaTek sensor pipeline and Android sensor framework, not to add a competing hook into application IPC.

## 4. Existing touch stack

The target module source also contains:
- `kernel/kernel_device_modules-6.6/drivers/input/touchscreen/` with multiple controller families, including FocalTech and ILITEK;
- `vendor/oplus/kernel/touchpanel/oplus_touchscreen/`;
- `vendor/oplus/kernel/touchpanel/oplus_touchscreen_v2/`.

This shows that PLC110's source includes both controller-specific input drivers and Oplus touch-panel framework code. Zen's `zen_touch.c` is an input-event injection path, not a replacement touchscreen-controller driver. A safe diagnostic effort should inspect the existing Linux Input and Oplus touch-panel status interfaces rather than reproducing injected input control.

## 5. Display component finding

ZenKernel's current `zen_mtk_ovl.c` advertises a MediaTek backend with `features = 0`; its principal init, pixel-submit and refresh operations return `-EOPNOTSUPP`. It is an ABI placeholder, not a working MTK overlay implementation. It should not be treated as a driver that can be ported to make display-control features work.

## 6. Current recommendation

The first practical implementation task should **not** be to add a duplicate gyroscope or touchscreen driver. Instead:

1. Obtain the final PLC110 build `.config` and verify the effective MediaTek sensor and touch-related options.
2. Inspect the active sensorhub/gyroscope and touch-panel initialization paths in the exact manifest revisions above.
3. Identify an existing read-only status or diagnostic source that can be safely exposed to an authorized service.
4. Only add SeeleKernel code if the existing framework does not already provide the required, legitimate diagnostic capability.

No Paradise source files have been copied. No files outside `SeeleKernel/` have been modified. No build has been triggered.
