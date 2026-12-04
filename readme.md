# LinuxOnCUDA (Linux On CUDA)

LinuxOnCUDA is a parallel RV32 RISC-V emulator running on Nvidia CUDA. It boots a NOMMU Linux 6.6.35 kernel across isolated machine namespaces, one per CUDA thread, each with private registers, CSRs, writable memory slice, console input ring, and output buffer.

On an RTX 3060 Ti (8 GB VRAM, 38 SMs, up to 58,368 threads), Linux 6.6.35 boots to an interactive BusyBox shell. At the 16 MB per-namespace boot floor, VRAM limits concurrency to roughly 450 to 480 namespaces.

## Memory and Isolation

* **Address map:** Guest RAM starts at `0x80000000` (`RAM_SIZE` bytes, no MMU). Bytes below `RO_SIZE` form a shared read-only prefix; bytes at or above `RO_SIZE` form each namespace's private read-write slice mapped at its natural address.
* **Template upload:** The host uploads one RAM template (kernel, initramfs, and `image/chimera.dtb`) and populates private slices on the GPU without per-namespace host allocation.
* **Isolation:** Namespaces cannot access another namespace's private memory. Writing to the shared read-only region faults and halts only the offending namespace while recording cause, address, and PC; other namespaces continue unaffected.
* **Sizing:** `RO_SIZE` defaults to `0`. Raising it to `_etext` shares kernel text (under 10% of a slice) because the initramfs unpacks into `tmpfs` inside each private slice. Booting requires at least 16 MB of RAM (12 MB fails; 10 MB panics with no init).

## Emulated Hardware and Execution

* **CPU and CSRs:** RV32I base set, full M extension, C extension expanded to 32-bit instructions before decode (required because ~62% of kernel text is compressed), and non-atomic A load-store pairs. Implements M-mode and U-mode via `MPP`, with `mstatus`, `mie`, `mip`, `mepc`, `mcause`, `mtvec`, `mscratch`, and `mtval`.
* **Devices:** CLINT (`mtime` and `mtimecmp`, advancing by a fixed quantum per retired instruction to match device tree `timebase-frequency`) and an NS16550-compatible UART (polled via timer without a PLIC; no PCI or block devices).
* **Execution and I/O:** Launches execute a bounded instruction count per namespace and preserve device state across launches. Stdin feeds namespace 0 via an input ring; UART output streams namespace 0 live and prints all buffers in namespace order at exit.
* **Networking (Stage 6, planned):** Per-SM non-CPU NIC controller threads will service a reserved virtio-net MMIO region (currently returning a bus error) over shared memory (intra-SM), global memory (inter-SM), and a host bridge/TAP interface.

## Status

* **Stages 1 to 4 (Done, verified via `verify.sh`):** RV32I isolation, M-mode traps and CLINT timer, NS16550 UART, and NOMMU Linux 6.6.35 (`CONFIG_NOMMU`, `CONFIG_ARCH_RV32I`) booting to BusyBox on GPU and CPU with byte-identical logs.
* **Stage 5 (Partial):** Multi-namespace boot works; scaling benchmarks across 1, 64, and 256 namespaces are pending.
* **Stage 6 (Planned):** Per-SM NIC controller threads and virtio-net MMIO.

## Licenses

Project source, scripts, generated `image/chimera.dtb`, tests, and docs are Copyright (C) 2026 Ivan Gaydardzhiev under **GPL-3.0-only** (`COPYING`).

* **`image/kernel.bin`:** Unmodified Linux 6.6.35 (**GPL-2.0-only**), `linux-6.6.35.tar.gz`, SHA-256 `ac16a412766714b739f3446c64621ddde4945d512f8ccf27c1a14b68b9ee3326`.
* **`image/rootfs.cpio.gz` and `image/initrd.bin`:** Built via Buildroot 2025.02.15 (`buildroot-2025.02.15.tar.xz`, SHA-256 `357ea9726e7ad0fcf7d964f1acb8a44b824eb2bc55a0ae19d87c0e4b3461b72e`), containing BusyBox 1.37.0 (**GPL-2.0-only**) statically linked against uClibc-ng (**LGPL-2.1-or-later**) plus Chimera init scripts (`etc/inittab`, `etc/init.d/rcS`, **GPL-3.0-only**).
* **Reproducibility and compliance:** `bootstrap.sh` reproduces unpatched upstream builds and supports `make legal-info` (source tarballs are omitted due to size limits). BusyBox can be rebuilt against modified uClibc-ng under LGPL-2.1 Section 6. The GPL-3.0-only emulator runs guest images as data (permitted aggregation under GPL-2.0-only Section 2 and GPL-3.0-only Section 5) using public hardware specs rather than copied guest code.
