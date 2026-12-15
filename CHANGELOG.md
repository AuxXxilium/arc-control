# Release notes

What each Arc Control release brings, the newest first. Arc Control is installed and updated from DSM's Package Center. The loader's own notes are in [Arc](https://github.com/AuxXxilium/arc/blob/main/CHANGELOG.md) and [Arx](https://github.com/AuxXxilium/arx/blob/main/CHANGELOG.md).

## 5.1.9

*2026-12-15*

- On a system where the processor runs with HWP (Intel Speed Shift), the processor picks its own clock and the governor has no effect. CPU Control no longer shows CPU Governor, CPU Frequency Scaling and Dynamic Power Saving there, and they can no longer be changed, not even through the API. Energy Performance Preference is the setting that steers the CPU then. Hardware Info still shows the governor, with a note that it has no effect, and a small "HWP" pill next to the CPU driver shows that HWP is on.
- Without HWP, Energy Performance Preference is no longer shown, since there is nothing to set. Instead the CPU Governor card says in one line why HWP is off, for example because the BIOS provides P-states. Before, it wrongly told you to boot without hwp_enable=0.
- New in CPU Control: an Intel Speed Shift (HWP) switch, on Intel CPUs with HWP and a loader that boots the custom kernel. With HWP on, the default again with the next custom kernel, the processor picks its own clock and uses less power under load. With HWP off, the CPU governor sets the clock. The switch is saved in the loader and takes effect after a restart; until then the card says that a restart is needed.
- New in CPU Control: Dynamic Scaling on AMD processors that have it (Ryzen 5000 and newer, Ryzen 4000 laptop processors, EPYC 7003 and newer) with a loader that boots the custom kernel, as on Intel: the processor picks its own clock, on by default, and the Dynamic Scaling card switches it off and on (saved in the loader, after a restart). Its four Energy Performance Preference modes and Clock Limit work there too. On AMD the CPU governor keeps its effect, so it stays on the page, and Hardware Info shows Dynamic beside it. Needs the next custom kernel release.
- CPU Control no longer shows the No frequency driver notice in a virtual machine, where the host scales the CPU.
- The CPU power in the CPU Control header is a pill, as in System Monitor, in one row with the Refresh button; on a phone that row sits under the title.
- New in CPU Control: Clock Limit sets the lowest and highest CPU clock in MHz. It works with HWP and without, is set again after every restart and works together with Energy Performance Preference. Dynamic Power Saving stays within it, and Reset to Default gives the CPU its full range back.
- With HWP on, a governor or Dynamic Power Saving saved before HWP was on shows as Old Speed Settings, with a button to remove it.
- An update of Arc Control keeps your CPU settings (threads, governor, turbo, Energy Performance Preference, Clock Limit and the rest). Before, every update removed them.
- Values that belong together now share one pill, with a thin line between them, for example the cores and threads of the CPU, or a CPU setting and Persisted. Before, they were joined by " | " or shown as separate pills. A card's buttons now sit in the same row as its pills, to their right.
- New: CPU power. CPU Control, the Overview and System Monitor show live in Watts what the CPU draws, and the RAM as well where the CPU reports it, read from the CPU's own energy counter. Disks, fans, the board and power supply losses are not included.
- Benchmark: the single-core test now runs on the fastest core, and processors with different kinds of cores show a single-core result for each kind.

## 5.1.8

*2026-12-14*

- The benchmark shows the GuC and HuC marks of Intel graphics only where the graphics driver is meant to load that firmware. Where it does not by design, for example on 9th generation graphics with the i915 driver or on graphics without HuC, no mark appears, and ✗ now only means that firmware the driver wants is not running.

## 5.1.7

*2026-12-14*

- The CPU's cores, threads and its performance/efficiency cores ("1P | 4E") stand right after the CPU name on the Overview and in Hardware Info, not in the card's title, since they describe the CPU and not the whole card.
- On real hardware without a CPU frequency driver, CPU Control says once why: the BIOS gives DSM no speed steps (enable Intel SpeedStep (EIST) or AMD Cool'n'Quiet and, if offered, OS-controlled power management). The cards show "Driver: none" instead of "unknown", the governor says it has no effect without a driver, and CPU Frequency Scaling is hidden then. Nothing of this appears in a VM.

## 5.1.6

*2026-12-14*

- The processor clock no longer shows "--" when the frequency driver reports no clock or 0. It is now read from /proc/cpuinfo, core by core.
- App installer 1.6.12: when a Surveillance Station install fails, it tells you why. If the Package Center build (9.3.1) is installed, which cannot be patched, it offers to replace it with 9.3.0 and keeps your recordings and settings. The DVA builds are offered only on DVA models.

## 5.1.5

*2026-12-14*

- The benchmark shows the highest processor clock it measured during the CPU test, under the scores. It is left out where the system only reports a fixed clock, as in most VMs.

## 5.1.4

*2026-12-14*

- Update & Rebuild no longer refuses an Arx or Arc rebuild with "The new DSM build (about … MB) does not fit on the loader disk's third partition" when the new build would have fit. It now refuses only when not even a build as large as the current one fits. If a build still runs out of room, your current build is put back and the loader boots DSM as before.

## 5.1.3

*2026-12-14*

- Update & Rebuild works with Arc 5 again. After an update to Arc 5.0.x the rebuild stopped with "The loader image on /mnt/p3 could not be unpacked - check that the mountloader addon is installed": Arc 5 renamed its build program and Arc Control still looked for the old name.
- Arc 5 and Arx 2 are new loaders: from Arc 4 or Arx 1 they are written as a new boot image, not installed as an update. Update & Rebuild no longer offers that update. It tells you to back up your configuration and write the new image to your USB stick (or replace the VM's boot image), with a link to the release. If Arc Control already updated your Arc 4 stick to Arc 5, write the new image as well. Updates within Arc 5, Arc 4 or Arx 2 work as before.
- The benchmark shows the graphics clock it measured during its test under each graphics result, and for Intel graphics two marks for whether its firmware (GuC, HuC) runs.

## 5.1.2

*2026-12-13*

- The benchmark says again why the graphics test could not run (5.1.1): a graphics card it could not test was left out of the report, as if it had not been selected.
- The benchmark adds one line on what the graphics reports when its test cannot run, to find the cause faster (5.1.2).

## 5.0.53

*2026-12-06*

- Driver Check says when a device has no driver because its module is blacklisted, on the loader's kernel command line (modprobe.blacklist) or in DSM's modprobe.d, instead of "did not load: look in the System Log".
- Signing in to Arc Control is checked more strictly: a directory (domain/LDAP) account is never taken for a local account of the same name, and the sign-in data no longer passes through the command line of the helper that runs tasks as root.
- A loader update or rebuild no longer leaves lines in DSM's bash_err.log after it finished.
- No thin edge around boxes in the light design either: the sidebar's current page, dialogs, tab bars, icons and chart tooltips are set apart by their shadow alone, as in the dark one.

## 5.0.50

*2026-12-04*

- Disks passed whole to a DSM VM (Proxmox scsi-block) no longer show as asleep: Arc Control shows their temperature and health and checks them for SMART alerts.
- Upgrading Arc Control, and its Overview and Network pages on 4.4 models with a virtio network card, no longer write errors to DSM's bash_err.log.

## 5.0

*2026-10-10 to 2026-10-27 (5.0.0 to 5.0.24)*

- **System Health on the Overview.** One card shows whether anything needs attention: temperatures, disks, storage and RAID. A warning can be cleared and only comes back if it gets worse
- **Storage checks.** "Check all data" reads every file on a volume, shows its progress and can be stopped. Damaged files are listed by name, old errors are shown in amber and only new ones in red, and errors that need nothing done can be cleared
- **System History:** charts from 1 hour to 30 days, collected in the background
- **Your own dashboard:** cards can be moved and resized on the Overview, Monitoring and Health & History pages
- **The widget** lets you choose its rows, shows System Health, fan, disk and NVMe temperatures and the network, and updates itself
- **Alerts with your own limits.** DSM's notification settings now live here: alerts, their limits, webhook and Discord. Only the update and boot alerts are on by default
- **Backups:** snapshots of the loader configuration, the encryption key, DSM's config backup and a full image of the loader stick
- **Driver Check** on the Debug tab shows which hardware has a driver
- Fewer false alarms: a disk is only reported as failing when it fails its own self-check, and messages from DSM's start no longer count as disk errors
- Disks stay asleep while Arc Control is open, and Standby is shown correctly
- The GPU card shows the real clock speed, and Standby while an Intel GPU sleeps
- Sign in with SSO and with directory (domain/LDAP) administrators
- A read-only monitoring API, with an example for ioBroker
- Loader updates show their release notes properly, the progress bar only moves forward, and Arx's Update & Rebuild no longer says "Finish" before the rebuild is done
- Click a disk's name to see its UUID. The M.2 preview in Storage Manager is no longer blocked by ad blockers
- A new glass look, plain language everywhere and more help
