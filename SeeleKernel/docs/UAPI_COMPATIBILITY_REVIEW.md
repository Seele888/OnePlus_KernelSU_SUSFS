# Paradise UAPI Compatibility Review

> Status: design review only. This document does not import the upstream header or implement its command handlers.
> Reference: ZenKernel `.github/actions/paradise/kernel-common/include/uapi/linux/paradise_uapi.h`.

## 1. Key distinction

The Paradise UAPI header defines ioctl numbers and C data layouts. It does not by itself provide a usable communication endpoint or implement the operations.

ZenKernel's `zen_core.c` obtains an anonymous file descriptor through a reboot-syscall probe and dispatches ioctl requests on that descriptor. This concealed trigger/entry mechanism is not part of the ordinary UAPI data-layout contract and will not be reproduced in SeeleKernel.

A client also needs a matching kernel handler, a supported way to obtain a file descriptor, compatible structure layout, and permission to use the interface. Therefore copying `paradise_uapi.h` alone does not make an existing Paradise client work.

## 2. Command-family review

| UAPI family | Examples in upstream header | SeeleKernel decision |
|---|---|---|
| Process discovery and remote memory | PID/list/module-base/memory read/write requests | Do not implement cross-process memory access or process-control ABI |
| Thread pointer / pointer-authentication data | TPIDR and PAC requests | Do not expose another process's protected execution state |
| Touch injection | Touch init/event/slot commands | Do not reproduce covert input injection; use Linux Input diagnostics or a purpose-built, explicitly authorized test path |
| Gyroscope modification | Gyro configuration command | Do not transparently intercept or alter application sensor streams; use standard read-only sensor interfaces |
| Hardware/PTE/clone breakpoints | Set/remove/config/records commands | Excluded from this port |
| Cross-CPU register control and sampling | IPI read/write/sample commands | Excluded from this port |
| UDP capture | Init/bind/read/stop commands | Do not reproduce hidden per-process packet capture; use documented, permission-controlled network diagnostics where justified |
| Display capability/status | MSM capability/status and pixel/refresh commands | Existing Zen MTK implementation is a stub returning no supported features; inspect the actual MTK DRM stack before designing anything |

This is a scope decision for this project, not a claim that every named upstream structure has identical semantics in every release.

## 3. What may be reused as engineering reference

The following design practices may be useful when defining a new, narrowly scoped interface:

- fixed-width integer fields instead of native-width pointers;
- explicit sizes and bounded arrays;
- explicit ABI/version fields where versioning is needed;
- compile-time structure size and offset assertions;
- consistent ioctl direction and error semantics;
- careful `copy_from_user()` / `copy_to_user()` validation.

These practices can inform a new interface, but the original command set and hidden transport should not be copied wholesale.

## 4. Recommended Android-facing route

Use the standard Android/Linux path for the chosen hardware capability:

- Sensors: existing sensor driver -> IIO/vendor Sensors HAL -> Android SensorManager, where supported.
- Touch: Linux Input subsystem -> Android InputReader; diagnostics should be read-only unless an explicit test-only control path is justified.
- Simple diagnostics: read-only sysfs attributes with SELinux labels and restrictive ownership.
- A genuinely custom operation: a documented device interface with strict ioctl validation, exposed to applications only through a privileged service/AIDL layer when required.

Do not grant ordinary apps unrestricted access to a raw kernel device node.

## 5. ABI compatibility policy

SeeleKernel does not claim compatibility with `paradise_api.h`, `libparadise_api.a`, or third-party Paradise applications.

Compatibility may be considered only for benign data structures or operations that are independently reviewed and safe to expose. An unchanged ioctl number is not sufficient evidence of compatibility: structure size, alignment, field meaning, transport, permission model, and return-value semantics must also match.

## 6. Review checklist for any future UAPI

- [ ] Is the requested capability a legitimate device function or diagnostic?
- [ ] Is there already a standard Linux/Android interface for it?
- [ ] Are all fields fixed-width and compat-safe?
- [ ] Are user pointers, lengths, offsets and array counts validated?
- [ ] Are operations restricted to the caller's authorized device/resource?
- [ ] Are permissions enforced by kernel checks and Android SELinux?
- [ ] Are error codes, lifetime, concurrency and ABI version documented?
- [ ] Are native tests and on-device tests available?
