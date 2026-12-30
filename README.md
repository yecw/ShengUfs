# ShengUfs

Qualcomm SM8550 UFS transport and persistent APFS/root storage driver for UniXNU.

- Supports 16 KiB CPU + 4 KiB SMMU hybrid operation, Stage-1 WB-IS coherent DMA, Auto-Hibern8, pipelined multi-slot `readv`, runtime-only UFS WriteBooster flag enablement, non-quarantining QSEE RPMB pass-through (`native_ufs_rpmb_transfer`), 96 MiB coherent WCN7850 Wi-Fi DMA, and 16x64 MiB DPU SMMU slots with per-range `TLBIVA`.

Sources match [UniXNU/ShengUfs](https://github.com/UniXNU/ShengUfs) at `d9cdb02ce0f9a601224612cbbc791dc71c101801`. That revision includes the 16 KiB `PAGE_SIZE` alignment of the verified-root policy buffer. The kebab 16K trees (`kebab-ios16-gpu` `orig-display-migration`, `UniXNU-kebab`) do not vendor this driver; they still build storage from the `kebab_ufs` patch series. The older `unixnu-kebab-4k` `drivers/NativeUfs` snapshot was not used.

Build and interface details: [documentation](https://unixnu.com/drivers/sheng-ufs). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).
