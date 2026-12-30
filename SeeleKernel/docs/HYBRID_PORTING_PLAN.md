# SeeleKernel Hybrid Porting Plan

> Status: planning baseline; no Paradise implementation has been copied or compiled for PLC110.
> Target: OnePlus Ace 5 Ultra (PLC110 / MT6991), Android 15 / ColorOS 15, Linux 6.6.89.
> Scope: this document governs changes under `SeeleKernel/` only. Existing workflows, device configs, build scripts and upstream kernel source remain untouched until separately authorized.

## 1. Objective

Use ZenKernel's Paradise port as a source of architectural and compatibility research, while building a maintainable, transparently exposed, permission-controlled driver interface for the target device.

The intended delivery path remains:

```text
SeeleKernel-owned source and integration helper
        -> build workspace kernel tree
        -> built-in kernel objects
        -> Image
        -> existing AnyKernel3 packaging
```

The successful baseline build and existing AK3 packaging flow are not the work items to redesign.

## 2. Source findings that affect the plan

- ZenKernel stores a kernel-side port under `.github/actions/paradise/kernel-common/kernel/paradise/` and a UAPI header under `include/uapi/linux/paradise_uapi.h`.
- Its integration action copies those files into the kernel worktree and adds a built-in Kbuild entry. This is an integration pattern, not proof that the port is compatible with MT6991 Linux 6.6.89.
- The ZenKernel communication entry in `zen_core.c` uses a reboot syscall probe and an anonymous file descriptor rather than a documented device node. SeeleKernel will not reproduce this concealed entry mechanism.
- `zen_compat.c` is coupled to the Paradise command set and internal helpers; it is not a stand-alone compatibility library.
- `zen_mtk_ovl.c` currently reports zero capabilities and returns `-EOPNOTSUPP` for the main display operations. It is not a working MediaTek overlay implementation.
- The separate `miyu-chan520/paradise_driver` repository describes a 4.9.337 Exynos target and builds `obj-m += paradise.o`; its generated target header does not establish automatic compatibility with the PLC110 6.6.89 tree.

## 3. Functional boundary

This project may research and implement ordinary device diagnostics and standard Linux/Android hardware interfaces, with explicit access controls.

The project will not port or recreate concealed communication channels, stealth or detection-evasion behaviour, unauthorized cross-process memory access, process hiding, or covert manipulation of another process's registers or execution.

Paradise components that are tightly coupled to those behaviours must not be copied as a package merely to preserve the old application ABI.

## 4. Hybrid work phases

### Phase A — audit and provenance

1. Record the exact upstream repository, branch/commit and file hashes before considering any source reuse.
2. Map each source file's dependencies, initialization path, kernel symbols and platform assumptions.
3. Check license and attribution requirements before copying any code.
4. Mark each component as reusable research, requires a clean redesign, or excluded.

Deliverable: source audit and dependency matrix under `SeeleKernel/docs/`.

### Phase B — select a concrete, legitimate device capability

Start with a read-only hardware diagnostic rather than a general-purpose process-control API.

Candidate routes:
- Sensor readings: first inspect the existing MTK sensor driver and IIO/Sensors HAL path; avoid adding a parallel interface if the standard path already works.
- Touch diagnostics: inspect the existing Linux Input device and expose only non-invasive status/diagnostic information.
- Display: inspect the actual MTK DRM/vendor display implementation. Do not treat ZenKernel's current `zen_mtk_ovl.c` stub as a functional driver.

Deliverable: one narrowly scoped capability specification with data source, permissions, failure behaviour and device-side validation.

### Phase C — define the user/kernel contract

Prefer standard kernel subsystems:
- IIO for appropriate sensor data;
- Linux Input for touch-device reporting;
- read-only sysfs attributes for simple diagnostics;
- a dedicated, documented device interface only when a standard subsystem is insufficient.

Any new UAPI must use fixed-width types, explicit ABI versioning, bounded buffers, well-defined errors and strict caller permissions. Android access must be mediated by appropriate device-node permissions and SELinux policy; do not make a node world-writable.

The Paradise UAPI header is a reference for ABI layout and versioning review, not an instruction to implement every legacy command. Existing Paradise SDKs are not presumed compatible with a redesigned interface.

Deliverable: a minimal, documented UAPI only for the selected safe capability.

### Phase D — implement and adapt in the target tree

1. Keep maintained source under `SeeleKernel/drivers/` and private headers under `SeeleKernel/include/`.
2. Keep target-tree changes as small, reviewable patches under `SeeleKernel/patches/`.
3. Add a repeatable, idempotent staging/check script under `SeeleKernel/scripts/`.
4. Check Kconfig dependencies, Makefile integration, symbol availability, locking, lifetime management, error paths and Android security policy against the actual MT6991 6.6.89 source tree.
5. Prefer a normal Kconfig-controlled built-in target over an unconditional top-level `obj-y` append.

Deliverable: a staged patch that is confined to the build workspace and can be reverted cleanly.

### Phase E — build integration and validation

The current GitHub Actions build does not call this independent workspace. A script placed under `SeeleKernel/` alone will therefore not run automatically.

Only after the staging script and source are reviewed should a separate, explicitly authorized change add one build step before kernel compilation. No current workflow/config/script outside `SeeleKernel/` is changed by this plan.

Validation gates:
1. script idempotence and clean diff checks;
2. compile against the exact target source and defconfig;
3. built-in symbol/object verification in the produced kernel;
4. boot and kernel-log verification on PLC110;
5. interface permission and SELinux tests;
6. userspace read-only functional test;
7. regression check that existing Image/AK3 packaging remains unchanged.

## 5. Initial directory ownership

```text
SeeleKernel/
├── drivers/       # reviewed driver implementation only
├── include/       # private and narrowly scoped UAPI headers
├── patches/       # minimal target-kernel integration patches
├── scripts/       # staging, preflight and validation helpers
├── configs/       # SeeleKernel-specific driver options
└── docs/          # audits, ABI notes, test plan and decisions
```

## 6. Current status

- [x] Independent workspace created.
- [x] Initial Paradise source review recorded.
- [x] Hybrid porting route selected.
- [ ] Choose the first safe device capability.
- [ ] Complete source dependency and license audit for that capability.
- [ ] Write its interface specification and tests.
- [ ] Implement the target-kernel adaptation.
- [ ] Obtain separate authorization before changing any build file outside `SeeleKernel/`.

## 7. Completion criteria

A component is not considered ported merely because it compiles. It must build for the exact PLC110 6.6.89 configuration, be present as built-in code, initialize safely, expose only its documented permissions and operations, pass device tests, and leave existing AK3 packaging intact.
