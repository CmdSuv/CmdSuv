<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Omar Yiğitcan Mengü — Anti-Cheat &amp; Kernel-Level Systems Developer" src="./assets/banner-dark.svg" width="825" />
</picture>

<br />

[![Linux Kernel Lore](https://img.shields.io/badge/lore.kernel.org-Patches-161b22?style=flat-square&logo=linux&logoColor=FCC624)](https://lore.kernel.org/all/?q=f%3Amenguomary%40gmail.com)
[![GitHub Profile](https://img.shields.io/badge/GitHub-@CmdSuv-161b22?style=flat-square&logo=github&logoColor=f0f6fc)](https://github.com/CmdSuv)
[![Email](https://img.shields.io/badge/Email-menguomary%40gmail.com-161b22?style=flat-square&logo=gmail&logoColor=70a5fd)](mailto:menguomary@gmail.com)
![Location](https://img.shields.io/badge/Location-Ankara%2C%20Turkey-161b22?style=flat-square&logoColor=38bdae)

</div>

---

### About

I'm **Omar Yiğitcan Mengü** — an **Anti-Cheat & Kernel-Level Systems Developer** focused on low-level systems programming, operating system internals, and digital forensics. I work close to the metal: analyzing how kernels, binaries, and protocols behave under the hood, designing runtime integrity and detection mechanisms, and contributing upstream to **Linux Kernel (`kernel.org`)**, **curl (`curl/curl`)**, **FreeDOS Kernel (`FDOS/kernel`)**, and **Grim Anti-Cheat (`GrimAnticheat/Grim`)**.

---

### Upstream Open-Source Contributions

| Project | Subsystem / Area | Contribution | Reference |
| :--- | :--- | :--- | :--- |
| **Linux Kernel** (`kernel.org`) | `fs/jfs` | Fixed 64-bit integer overflow (`U64_MAX + 1` → `ZERO_SIZE_PTR` dereference) in `dbDiscardAG()` with `dbMount()` validation | [lore patch](https://lore.kernel.org/r/20261122-jfs-fix-dbdiscardag-overflow-v1-1-c3b3230242dc@gmail.com) |
| **Linux Kernel** (`kernel.org`) | `staging/greybus/bootrom` | Fixed `__le32` endianness debug logging in `gb_bootrom_firmware_size_request()` & moved `fw->size` check under `bootrom->mutex` | [v2 (1)](https://lore.kernel.org/r/20261204182526.414-1-menguomary@gmail.com) · [v2 (2)](https://lore.kernel.org/r/20261204182529.428-1-menguomary@gmail.com) |
| **Linux Kernel** (`kernel.org`) | `staging/most/dim2` | Removed dead code and unused `sysfs.h` header | [lore patch](https://lore.kernel.org/r/20261122-dim2-remove-unused-sysfs-h-v1-1-369ee2d0e438@gmail.com) |
| **curl** (`curl/curl`) | `tool_operate` | Restricted `--remote-time` (`-R`) timestamp updates in `post_close_output()` to files opened by the transfer, with regression tests | [PR #24133](https://github.com/curl/curl/pull/24133) |
| **FreeDOS Kernel** (`FDOS/kernel`) | `INT 21h / AH=46h` | Fixed `DosForceDup()` out-of-bounds JFT access and `dup2(h, h)` handle corruption | [PR #279](https://github.com/FDOS/kernel/pull/279) |
| **Grim Anti-Cheat** (`GrimAnticheat/Grim`) | Packet / Tick Engine | Replaced legacy 15ms heuristic with deterministic `CLIENT_TICK_END` tick boundaries for queued block places/breaks | [PR #3041](https://github.com/GrimAnticheat/Grim/pull/3041) |

---

### Featured Projects

| Repository | Stack | Overview |
| :--- | :--- | :--- |
| **[NoEscapeAC](https://github.com/CmdSuv/NoEscapeAC)** | `C++20` · `AVX2` | Cross-platform (Linux & Windows) Ring-3 Anti-Cheat featuring AVX2 SIMD scanning, JIT-aware memory forensics, inline unhooking, and PCIe DMA detection |
| **[Minishell-X](https://github.com/CmdSuv/Minishell-X-A-POSIX-Compliant-Minimalist-Shell-Written-in-Pure-x86-64-Assembly)** | `x86-64 NASM` | POSIX-compliant minimalist shell built completely from scratch in pure x86-64 Assembly using direct Linux `syscall`s |
| **[SS-KERNEL-LINUX](https://github.com/CmdSuv/SS-KERNEL-LINUX)** | `Python` · `eBPF` · `Ring-0` | 9-layer Linux forensic inspection suite with transient Ring-0 kernel, eBPF, and IOMMU analysis |
| **[TerrainFinder](https://github.com/CmdSuv/TerrainFinder)** | `C++` | Multithreaded real-time 3D terrain pattern matcher using true surface-height density calculation from a single screenshot |
| **[OmniBrute](https://github.com/CmdSuv/OmniBrute)** · **[SysPulse](https://github.com/CmdSuv/SysPulse)** | `C++` · `C#` | Multi-language cryptographic benchmarking framework & high-performance hardware diagnostics suite |

---

### Core Engineering Domains

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>Anti-Cheat Engineering</h4>
      Runtime integrity verification, packet-level detection logic, inline unhooking, PCIe DMA detection, and user/kernel-mode bypass analysis.
    </td>
    <td width="33%" valign="top">
      <h4>Kernel-Level Systems</h4>
      OS internals, filesystems, memory &amp; locking invariants, syscall paths, driver auditing with <code>sparse</code>, <code>smatch</code>, and <code>Coccinelle</code>.
    </td>
    <td width="33%" valign="top">
      <h4>Low-Level Forensics</h4>
      Live memory forensics, binary &amp; instruction-level analysis, execution tracing, eBPF/IOMMU inspection, and DFIR artifact tooling.
    </td>
  </tr>
</table>

---

### Languages & Toolchain

<p>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++20" />
  <img src="https://img.shields.io/badge/x86%20%2F%20x86--64%20ASM-6E4C13?style=flat-square&logo=assemblyscript&logoColor=white" alt="x86-64 Assembly" />
  <img src="https://img.shields.io/badge/Linux%20Kernel-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux Kernel" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/Static%20Analysis-sparse%20%7C%20smatch%20%7C%20Coccinelle-161b22?style=flat-square&logo=gnu&logoColor=70a5fd" alt="Kernel Static Analysis" />
</p>

- **C / C++20** — OS kernels, systems programming, SIMD memory scanners, kernel/user-mode components
- **x86 / x86-64 Assembly** — Direct syscall programming, 16-bit/64-bit debugging, reverse engineering & OS internals
- **Java** — Deterministic packet-level anti-cheat engines, JVM tooling, and backend systems
- **Python / C#** — DFIR & eBPF/IOMMU forensic tooling, hardware diagnostics, automation, and static-analysis workflows

---

<div align="center">

<h3>GitHub Stats</h3>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/stats-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/stats-light.svg" />
    <img alt="Yigitcan's GitHub Stats" src="./assets/stats-dark.svg" height="175" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/langs-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/langs-light.svg" />
    <img alt="Most Used Languages" src="./assets/langs-dark.svg" height="175" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/streak-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/streak-light.svg" />
    <img alt="Contribution Streak and 30-Day Activity" src="./assets/streak-dark.svg" width="738" />
  </picture>
</p>

</div>
