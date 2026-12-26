<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Omar Yiğitcan Mengü — Systems, Kernel &amp; Anti-Cheat Engineering" src="./assets/banner-dark.svg" width="820" />
</picture>

<br />

<img align="right" src="./assets/portrait.gif" alt="CmdSuv" width="164" />

<p>
  <img src="./assets/tr-flag.gif" alt="Türkiye" height="22" align="absmiddle" />
  &nbsp;&nbsp;<em>Low-level security, OS internals, and digital forensics.</em>
</p>

I build anti-cheat systems, binary &amp; memory forensic analyzers, and hardened native tooling — primarily in `C`, `C++20`, `Rust`, and `x86-64 Assembly`.

Most of my time goes into reading kernel code, chasing subtle memory and locking bugs, and sending fixes upstream.

<br clear="right" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/sec-upstream-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/sec-upstream-light.svg" />
  <img alt="01 Upstream Contributions" src="./assets/sec-upstream-dark.svg" width="820" />
</picture>

- **Linux Kernel** · `fs/jfs` overflow fix, `greybus/bootrom` locking &amp; endianness, `most/dim2` cleanup — [lore.kernel.org](https://lore.kernel.org/all/?q=f%3Amenguomary%40gmail.com)
- **curl** · `--remote-time` output file restriction &amp; regression tests — [PR #24133](https://github.com/curl/curl/pull/24133)
- **FreeDOS Kernel** · `DosForceDup()` bounds &amp; handle fix — [PR #279](https://github.com/FDOS/kernel/pull/279)
- **Grim Anti-Cheat** · deterministic `CLIENT_TICK_END` tick boundaries — [PR #3041](https://github.com/GrimAnticheat/Grim/pull/3041)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/sec-work-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/sec-work-light.svg" />
  <img alt="02 Selected Work" src="./assets/sec-work-dark.svg" width="820" />
</picture>

- **[NoEscapeAC](https://github.com/CmdSuv/NoEscapeAC)** `C++20` · Cross-platform Ring-3 anti-cheat with AVX2 memory forensics, inline unhooking, and DMA detection.
- **[Minishell-X](https://github.com/CmdSuv/Minishell-X-A-POSIX-Compliant-Minimalist-Shell-Written-in-Pure-x86-64-Assembly)** `x86-64 ASM` · Minimalist POSIX shell written from scratch in pure NASM using direct Linux syscalls.
- **[SS-KERNEL-LINUX](https://github.com/CmdSuv/SS-KERNEL-LINUX)** `Python · eBPF` · Multi-layer Linux forensic inspection suite covering kernel, eBPF, and IOMMU state.
- **[TerrainFinder](https://github.com/CmdSuv/TerrainFinder)** `C++` · Multithreaded 3D terrain pattern matcher from single-frame surface height density.

<br />

---

<p>
  <img src="./assets/tr-flag.gif" alt="Türkiye" height="16" align="absmiddle" />
  &nbsp;<sub><code>Ankara, Türkiye</code> &nbsp;·&nbsp; <a href="mailto:menguomary@gmail.com">menguomary@gmail.com</a> &nbsp;·&nbsp; <a href="https://lore.kernel.org/all/?q=f%3Amenguomary%40gmail.com">lore.kernel.org</a> &nbsp;·&nbsp; <a href="https://github.com/CmdSuv">@CmdSuv</a></sub>
</p>
