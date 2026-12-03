

# Camp Kernel — Samsung Galaxy A13 (`SM-A135F`)

**Modernizing Linux 4.19 Non-GKI on Exynos 850 with Upstream CIP Security, SukiSU, Native KPM, SuSFS, NoMount, BORE & Maple**


> [!TIP]
> **Built for longevity, tuned for daily smoothness.** Legacy Non-GKI 4.19 devices shouldn't be left behind — **Camp Kernel** brings modern upstream security updates, next-gen root & hiding frameworks, and desktop-class scheduling right to your Galaxy A13 via a fully automated GitHub Actions pipeline.

## Why Camp Kernel?

No bulky kernel source is stored in this repository. Everything is built cleanly from upstream on every run — pulling fresh commits, resolving Exynos 850 merge conflicts automatically, verifying every critical symbol in `System.map`, and outputting flash-ready **`Image`** and **`dtb.img`** files.

| Category | What's Inside |
| :--- | :--- |
| **Upstream Base** | [Exynos 850 LineageOS 24](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FSamsung-Galaxy-A13-A135F-Development%2Fandroid_kernel_samsung_exynos850) (`4.19.325`) + automated **Linux 4.19 CIP / ST** upstream security merges (`linux-4.19.y-st-rc`, `-st`, `-cip`) |
| **Toolchain** | **AOSP / Google Clang (Auto-Latest)** — automatically resolves the newest `clang-r*` prebuilt across Android LLVM branches (Clang 24+ ready); easily swappable with **Neutron Clang** if preferred |
| **Root & Extensions** | [**SukiSU (`builtin`)**](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU.git) — dedicated Non-GKI branch with `selinux_hide`, `avc_spoof`, `mount_hide`, `uts_spoof`, `cpu_spoof`, `hosts_redirect`, and `module_blacklist` |
| **Native KPM** | **`CONFIG_KPM=y` built natively** (no blind CI `patch_linux` — patch cleanly inside SukiSU Manager using **KPM Patch**) |
| **Stealth & VFS** | **Non-GKI SuSFS (`v2.4.0`)** via [JackA1ltman/NonGKI_Kernel_Build_2nd](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd) with Exynos 850 `fs_context` & `show_options` fixes ([samakshkambxj](https://github.com/samakshkambxj)) + built-in [**NoMount**](https://github.com/maxsteeel/nomount) (`CONFIG_NOMOUNT=y`) mountless VFS metamodule support |
| **Schedulers** | **BORE 5.1.0** Burst-Oriented CFS CPU Scheduler + **Maple** I/O Scheduler (legacy & `blk-mq`, default on boot) + **TEO** CPUIdle governor |
| **Performance & Power** | Optional CPU UC/OC (`130–2314 MHz`), GPU OC (`100–1196 MHz` + Mali adaptive PM, plus A12s minimal GPU rows from [ProjectDozG/android_kernel_samsung_a12s](https://github.com/ProjectDozG/android_kernel_samsung_a12s)), safe kernel-margin undervolting, all 7 CPU governors built in, **BBR + `fq_codel`**, `HZ=300`, **LZ4**, and **KSM** |

> [!IMPORTANT]
> **Verified on Android 14,15,16+.** Camp Kernel (`Image` + `dtb.img`) is built  and verified booting with SukiSU, SuSFS, NoMount, BORE, Maple, and manager-patched KPM active on these mentioned Android versions. Always flash **both** `Image` and `dtb.img` together so CPU/GPU frequency tables stay in sync.
Note: On Android 13 it cause issue of Ui crashes and reboot so no recommended move to Android 14+ and above (like port or custom roms AOSP)

## Quick Start

1. **Run a Build:** Open the **Actions** tab → select **Build Camp Kernel TEST CIP (A135F)** → click **Run workflow** and pick your preferred options.
2. **Download Output:** Grab `Image` and `dtb.img` from the workflow artifact (`Camp-SukiSU-Nova-Image`) or the published GitHub Release.
3. **Flash & Enable KPM (Optional):**
   - Flash both `Image` and `dtb.img` (or pack into your boot/AnyKernel3 zip).
   - To activate KPM, open **SukiSU Manager → Install → KPM operation → `KPM Patch`** on your kernel/boot image.
   - To use mountless modules, install the latest [**NoMount Metamodule ZIP**](https://github.com/maxsteeel/nomount/releases) inside SukiSU Manager — it automatically detects the built-in `CONFIG_NOMOUNT=y` driver.

> [!NOTE]
> **Verify Active Tweaks After Boot:**
> ```bash
> uname -r                                 # Confirm Camp + CIP release string
> cat /proc/sys/kernel/sched_bore          # 1 = BORE CPU scheduler active
> cat /sys/block/mmcblk0/queue/scheduler   # [maple] = Maple I/O active by default
> ```

## Repository Layout

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to expand folder &amp; patch structure&lt;/strong&gt;&lt;/summary&gt;

```text
.github/
├── workflows/
│   └── Camp.yml                               # Main automated CI workflow (AOSP Clang + CIP + SukiSU + SuSFS + NoMount + BORE/Maple)
└── aria/
    ├── boresched-4.19.111.patch               # BORE 5.1.0 Burst-Oriented Response Enhancer CPU scheduler
    ├── mapleiosched-4.19.111.patch            # Maple I/O scheduler (legacy + blk-mq port for Exynos 850)
    ├── susfs-2.3.0-vfs-create-mount.diff      # Exynos 850 fs_context (vfs_create_mount) SuSFS compatibility fix (samakshkambxj)
    ├── susfs-2.3.0-no-show-options2.diff      # SuSFS /proc/mounts show_options() compatibility fix (samakshkambxj)
    ├── pkenti-core.diff                       # CPU/GPU limits (exynos-acme, ect_parser, ufc, tmu, gpex_*)
    ├── pkenti-dts-cpu.diff                    # CPU frequency table (130 - 2314 MHz) in exynos3830.dts
    ├── pkenti-dts-gpu.diff                    # GPU frequency table (100 - 1196 MHz) in exynos3830.dts
    ├── pkenti-gpu-pm.diff                     # Mali adaptive power policy (full GPU OC mode)
    ├── a12s-dts-gpu.diff                      # Minimal A12s GPU OC rows for exynos3830.dts (ProjectDozG/android_kernel_samsung_a12s)
    ├── pkenti-teo.diff                        # TEO CPUIdle governor
    ├── pkenti.config                          # Network (BBR, fq_codel), HZ=300, LZ4, KSM & debug-off config
    ├── selinux-always-permissive.diff         # Optional SELinux always-permissive patch
    ├── path-umount.diff                       # path_umount backport for KernelSU umounting
    └── mkdtbimg.py                            # Packages compiled exynos3830.dtb into flashable dtb.img
```

&lt;/details&gt;

## Key Workflow Options

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to expand customizable build inputs&lt;/strong&gt;&lt;/summary&gt;

| Input | Default | Description |
| :--- | :--- | :--- |
| `clang_version` | `latest` | Auto-fetches the newest AOSP Clang `clang-r*` (or accepts a pinned revision / direct `.tar.gz` URL) |
| `cip_merge` | `linux-4.19.y-st-rc` | Merges upstream Linux 4.19 CIP / ST branch (`-st-rc`, `-st`, `-cip`, or `none`) |
| `ksu_hook_mode` | `susfs` | `susfs` (Non-GKI SuSFS inline hooks), `branch_link` (ARM64 hookless), or `syscall_table` |
| `kpm_enable` | `true` | Builds native `CONFIG_KPM=y` into `Image` (ready for SukiSU Manager `KPM Patch`) |
| `nomount_enable` | `true` | Integrates built-in NoMount VFS metamodule support (`CONFIG_NOMOUNT=y`) |
| `extra_sched_tweaks` | `both` | `both` (BORE CPU + Maple I/O), `bore`, `maple`, or `none` |
| `freq_method` | `minimal` | `minimal` (A12s Lineage style: safe boot parameters + GPU rows) or `full` (pkenti firmware tables + Mali adaptive PM) |
| `cpu_freq_mode` / `gpu_freq_mode` | `stock` / `stock` | Choose `stock`, `uc` (`130-2002 MHz`), or `oc` (CPU up to `2314 MHz`, GPU up to `1196 MHz`) |
| `cpu_undervolt_uv` / `gpu_undervolt_uv` | `0` / `0` | Kernel built-in margin undervolt in microvolts (e.g., `25000`; capped at `100000`) |
| `cpu_governor` / `cpu_idle_teo` | `schedutil` / `true` | All 7 CPU governors built in + TEO idle governor |
| `selinux` | `enforcing` | `enforcing` (recommended) or `permissive` |

&lt;/details&gt;

> [!CAUTION]
> Always keep a working backup of your stock `boot.img` before testing new builds, overclocking, undervolting, or applying KPM patches. Undervolting and aggressive overclocking depend on your individual silicon lottery.

## Credits & Upstream Projects

- **Kernel Base:** Samsung & [Samsung-Galaxy-A13-A135F-Development](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FSamsung-Galaxy-A13-A135F-Development%2Fandroid_kernel_samsung_exynos850) (`lineage-24.0`)
- **Upstream Security:** [Linux CIP (Civil Infrastructure Platform)](https://www.google.com/search?q=https%3A%2F%2Fgit.kernel.org%2Fpub%2Fscm%2Flinux%2Fkernel%2Fgit%2Fcip%2Flinux-cip.git)
- **Root & KPM:** [SukiSU (`builtin`)](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU.git) & [KernelSU](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ftiann%2FKernelSU)
- **SuSFS & Exynos 850 Integration:** [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu), [JackA1ltman/NonGKI_Kernel_Build_2nd](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd), and [samakshkambxj](https://github.com/samakshkambxj) (SuSFS compatibility implementation files)
- **NoMount:** [maxsteeel/nomount](https://github.com/maxsteeel/nomount)
- **Major Exynos 850 & A135F Tweaks:** [pkenti (Kenzti/android_kernel_samsung_a13_rissu)](https://github.com/Kenzti/android_kernel_samsung_a13_rissu), [physwizz (A135f-U-u5-SA)](https://github.com/physwizz/A135f-U-u5-SA), and [ProjectDozG/android_kernel_samsung_a12s](https://github.com/ProjectDozG/android_kernel_samsung_a12s) (A12s minimal GPU tweaks)
- **Schedulers (BORE & Maple I/O):** [ubelstahl (exynos850-mercury/kernel-exynos850-ce)](https://github.com/exynos850-mercury/kernel-exynos850-ce) (Exynos 850 4.19 ports), Masahito Suzuki (BORE), and Joe Maples (Maple I/O)
- **Toolchains:** [AOSP / Google Clang](https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86/) & [Neutron Clang](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FNeutron-Toolchains%2Fclang-build-catalogue)
