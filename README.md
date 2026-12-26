<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Omar Yiğitcan Mengü — Systems, Kernel &amp; Anti-Cheat Engineering" src="./assets/banner-dark.svg" width="820" />
</picture>

I build low-level security tooling, anti-cheat systems, and forensic analyzers — mostly in **C**, **C++**, **Rust**, and **x86-64 Assembly**.

I like reading kernel code, chasing down memory and concurrency bugs, and sending fixes upstream.

<br />

#### Upstream

- **Linux Kernel** — `fs/jfs` overflow fix, `greybus/bootrom` locking & endianness, `most/dim2` cleanup · [lore.kernel.org](https://lore.kernel.org/all/?q=f%3Amenguomary%40gmail.com)
- **curl** — `--remote-time` output file restriction & regression tests · [PR #24133](https://github.com/curl/curl/pull/24133)
- **FreeDOS Kernel** — `DosForceDup()` bounds & handle fix · [PR #279](https://github.com/FDOS/kernel/pull/279)
- **Grim Anti-Cheat** — deterministic `CLIENT_TICK_END` tick boundaries · [PR #3041](https://github.com/GrimAnticheat/Grim/pull/3041)

<br />

#### Selected Work

- **[NoEscapeAC](https://github.com/CmdSuv/NoEscapeAC)** `C++20` — Cross-platform Ring-3 anti-cheat with AVX2 memory forensics, inline unhooking, and DMA detection.
- **[Minishell-X](https://github.com/CmdSuv/Minishell-X-A-POSIX-Compliant-Minimalist-Shell-Written-in-Pure-x86-64-Assembly)** `x86-64 ASM` — Minimalist POSIX shell written from scratch in pure NASM using direct Linux syscalls.
- **[SS-KERNEL-LINUX](https://github.com/CmdSuv/SS-KERNEL-LINUX)** `Python · eBPF` — Multi-layer Linux forensic inspection suite covering kernel, eBPF, and IOMMU state.
- **[TerrainFinder](https://github.com/CmdSuv/TerrainFinder)** `C++` — Multithreaded 3D terrain pattern matcher from single-frame surface height density.

<br />

---

<sub>[menguomary@gmail.com](mailto:menguomary@gmail.com) &nbsp;·&nbsp; [lore.kernel.org](https://lore.kernel.org/all/?q=f%3Amenguomary%40gmail.com) &nbsp;·&nbsp; [@CmdSuv](https://github.com/CmdSuv)</sub>
