# Release notes

What each Arc Control release brings, the newest first. Arc Control is installed and updated from DSM's Package Center. The loader's own notes are in [Arc](https://github.com/AuxXxilium/arc/blob/main/CHANGELOG.md) and [Arx](https://github.com/AuxXxilium/arx/blob/main/CHANGELOG.md).

## Next

## 5.1.75

*2027-01-02*

- **Live values follow faster.** Load, clock, temperature and power are read every 3 seconds, drives, network and graphics on the Overview every 4, apps and fans every 5, System Health and the storage page every 15. Nothing is read while DSM has the window minimised or the browser tab is in the background; opened again, the page is up to date at once.
- **The clock of an Intel GPU shows again under a light load.** With one video playing, the GPU Monitor mostly said Standby beside a load of a few percent. Standby now only shows while the GPU really rests.
- **No more needless driver warnings on older boards.** The slow USB 1.1 controllers beside the fast ones, and Radeon graphics older than the amdgpu driver supports (such as the HD 4250 in an HP MicroServer), stay listed under Tools but no longer count as a problem. The warning can be switched on again there.

## 5.1.74

*2027-01-02*

- **Arc Benchmark 2.1: "Kernel IOPS" now shows the real differences between processors.** Until now one helper thread of the kernel held it back, so very different processors came out nearly alike. The new values are several times higher and do not compare with earlier ones. All other values do.

## 5.1.73

*2027-01-02*

- **Update & Rebuild shows the real release notes** of the loader, for every version since the one you have installed. Until now there was only a link.
- **Benchmark:** the processor's clock is now measured instead of read from its driver. It is right on every processor, with and without turbo, and in a virtual machine.
- Scroll bars in Chrome and Edge are slim and in the app's own look again.

## 5.1.72

*2027-01-01*

- **Calmer cards:** the coloured corners are gone. A card is lightly tinted in amber or red only when something is wrong with it, with a dot of the same colour beside its name; everything that is fine simply looks normal.
- **Arc Benchmark 2.0:** storage is measured past every cache, with 4K accesses and the time the slowest 1% take, so older storage results do not compare. The new kernel test leaves the disks out and shows what another kernel makes of the same NAS. CPU and GPU scores stay comparable. Results you publish go to nDesk and the public score list, and a stopped run leaves nothing behind.
- **Background work on the efficiency cores:** on processors with performance and efficiency cores, scrubbing, media indexing and backups now run on the efficiency cores from the start, so the fast cores stay free for you. What you have chosen yourself stays as it is. Change it under CPU, Workload Core Assignment.
- **Snapshots of the loader configuration:** when nothing has changed since the last one, Arc Control now says so instead of reporting a new snapshot.
- **Image of the loader disk:** it now also works where the loader is on a SATA or NVMe disk, as in many virtual machines. Until now it failed because the size of the disk was read as 0.

## 5.1.71

*2026-12-31*

- **Everything behind one gear:** the language, light and dark, the colour and all other settings are now in the gear at the top right, and the window opens in your language at once instead of changing to it piece by piece.

## 5.1.70

*2026-12-31*

- **No more white flash in dark mode.** With the dark look on, the window was white for a moment before it turned dark.
- **Fleet:** updates you have installed disappear from the list at once, not only with the next check.
- **Fleet:** the window with the updates is no longer covered by the next device's card.

## 5.1.69

*2026-12-31*

- **Overview: the window no longer freezes while you change its size.** At a few sizes the drawing of the mainboard went back and forth without end, and the browser tab stood still.

## 5.1.68

*2026-12-30*

- **Arc Control speaks German, French, Spanish, Russian and Turkish**, following your DSM language or your choice in the appearance menu. The desktop widget and Package Center do too. Dates and times follow the language.
- Security: the terminal and the built-in helpers are up to date.
- In every language but English the graphics figures no longer appear twice.
- Overview: beside a picture of your own, the boxes with the hardware are in even rows.

## 5.1.67

*2026-12-30*

- **Fleet: choose what the cards show.** The gear offers load, clock, GPU, network, power, UPS, SSD wear, the last backup and more. Each administrator has their own choice.
- Fleet: a line for the last hour behind load, temperature and network.
- Fleet: storage, drives, CPU power and updates of all devices together on top. Devices with a problem come first.
- Fleet opens faster, and a device that is switched off no longer holds up the page.
- Fleet: serial numbers of drives are no longer sent to the other devices.
- After a first installation from the command line, Arc Control answered with error 502 until it was started. It works at once now.

## 5.1.66

*2026-12-29*

- **Important:** a restart right after Rebuild, or Update and rebuild, could delete the boot files of the loader, and the NAS did not start any more. The job now says it is done only when the loader disk is released, and a restart before that is refused.

## 5.1.65

*2026-12-29*

- Arrows from and to the drives show what is read and written, in place of R and W.
- **CPU:** the choice between Dynamic and Governor stands beside the modes. It takes effect after a restart.
- Readings stand as tiles with a small picture. The loader buttons and the rings at the top are smaller.
- Buttons such as Details, Statistics and Control are symbols now, with their name when you point at them. The menu on the left ends after its last entry.
- The cards for drives, volumes and network ports show with one coloured corner how all of them are. Only the one with a fault is marked inside.
- A network port with many transfer errors, or a port of a bond without a link, is told on the Overview.
- Driver Check: when a drive does not start although its driver is there, it says so, with the reason from the system log. Another disk with a loader on it is named as such.

## 5.1.64

*2026-12-29*

- Overview: CPU, memory, temperature, network and drives stand beside the picture of the board, each with its last hour. With several fans, each one has its own bar and percent, and one that stopped is named. The speed in rpm shows when you point at it.
- Overview: Update, Rebuild and Configure are at the top right now, with the installed loader version and a newer one when there is one. The rings and the loader's own card are gone.
- Overview: the Network card lists every network adapter with what goes through it now, and the picture of the board shows their IP addresses.
- Overview: when a newer loader is out, the corner of the state card turns amber.
- Overview: in a wide window the network stands to the right of the storage. Where that does not fit, the volumes stand side by side.
- Overview: only the Storage card has a coloured corner. What is wrong with a volume stands in its own line, for example "Drive 5 reports errors".
- Overview: storage controllers have short names, for example "LSI SAS2008".
- Overview: with a picture of your own, the clock is in the CPU box and the other boxes stand in two columns of the same height. In a narrower window, load and temperature stand below the picture.
- In DSM, Arc Control opens in a larger window, never larger than the desktop. If you opened it before, DSM keeps the size it remembers.
- The menu ends after its last entry.
- System History, Fleet and the memory alert count memory like the other pages, without the cache. Before, they showed more than was in use.

## 5.1.63

*2026-12-28*

- Overview: with a picture of your own, the parts stand beside it in labelled boxes again: CPU, GPU, board, memory, kernel, network and drives, with clock and temperature as bars.
- Overview: a picture of your own keeps its shape. Before, one that was not square was squeezed. Choose your picture again to correct it.
- System: every CPU core is a field that fills with its load. The numbers show when you point at it. Several processors stand apart, with their clusters of cores.
- Update & Rebuild: "up to date" is only said when GitHub has answered. Its hourly limit no longer hides a new loader version, and an update works then as well.
- System: three or more graphics cards stand together, all in the same size.
- Every page that shows a state is read again every ten seconds while it is open, also the list of apps. Before, an app you started or stopped only showed after opening the page again.
- Scrollbars are thin and without arrow buttons in Chrome and Edge.
- Update & Rebuild: an arrow leads from your loader version to the newest one.

## 5.1.62

*2026-12-28*

- Overview: the name of your mainboard stands above its picture.

## 5.1.61

*2026-12-28*

- Health report and Storage Health: disks behind a SAS controller (HBA) are included, SATA and SAS. Before, the report said "no S.M.A.R.T. readings yet" for them.
- The dark look for DSM no longer touches Arc Proxy, VCRT and the NVIDIA driver, which have their own.

## 5.1.60

*2026-12-27*

- System: each controller has its drives in a box of its own, in two columns with a line to every drive.
- System: the graphics card stands beside memory, fans and temperatures, the drives have the whole width.
- Network ports without a cable have a grey corner, connected ones a green corner.

## 5.1.59

*2026-12-27*

- Every page has a new look: the state first, as one plain sentence, then pictures, rings and curves instead of long lists. Details are behind a button or the "?".
- Overview: one card says whether the NAS is all right, with CPU, memory, temperature and storage as rings. Below it are the drives of each volume, the way to the internet, the loader and your apps.
- Processes have a page of their own under Monitoring.
- Buttons such as add, edit, delete, start and stop are icons. Their name appears when you point at one.
- The board on the Overview shows the speed of the network port that leads to the router as well.
- System: drives hang on their controller, each joined to it by a line, two controllers beside each other. NVMe drives have a group of their own.
- System: under Network only the real ports and bonds are listed. A VLAN is on the Network page, together with the port it runs on.
- Status corners: a card shows its state at its upper left corner. On the state card of every page green means all is well, amber and red ask for a look, blue is at work and grey is off. A device in the Fleet, a drive, a fan or a volume has its own. The Storage and Network cards of the Overview show the corner instead of the words OK and Connected. With several volumes each has its own corner, so you see at once which one is meant. The loader card is green while the loader is up to date and amber when there is an update.
- The statistics of the CPU clock show again how long the CPU was asleep, next to the lowest clock, normal and turbo.
- A bell at the top of every page shows the latest messages and a loader update. Its number counts what is new since you last looked. The list at the end of the Overview is gone.
- System History: choose which temperatures the chart shows. The choice is kept.
- The front LEDs show which mode is active: automatic, on or off.
- A volume with an SSD cache is named by its own RAID type. A RAID 0 with a cache was shown as SHR.
- The model no longer reads "Unknown" for some minutes when two pages ask at the same moment.
- Dialogs close with the x alone. Where there is something to save, Save stands at the bottom.
- An app you installed by hand is no longer listed with an update to the version before it.
- The load of a graphics card is that of its busiest part, and its name stands below: a card that converts videos no longer shows 0 %. All parts are listed in the details.
- The temperature limits for drives start at 55 °C, for NVMe drives at 70 °C, instead of 60 °C for both. They count for the temperature alert, the drive forecast and the warning on System Health. Limits you have saved stay, and an alert that is off stays off.
- The weekly report, the log package and the system log on the Debug page and alerts show only the last four characters of serial numbers and MAC addresses.
- The log package from the Debug page no longer contains secrets: the loader's access token, passwords, keys, cookies and webhook addresses are taken out. Delete older packages you posted in public.

## 5.1.46

*2026-12-26*

- Drives and network adapters are named by maker and model instead of sata1 or eth0 on System, Network, Storage Health and System History. The system's name appears when you point at one.
- Overview: the lines from the board to its devices are short.

## 5.1.45

*2026-12-26*

- Fleet: boxes that share a certificate, such as a wildcard certificate, can now be paired.
- Storage Health: the 24 h wake-up trace is recorded in memory only. It no longer fills the system log, which could slow a NAS down badly.
- Debug: the load log opens at once, even when it is long.

## 5.1.44

*2026-12-26*

- A right-click on a link opens a menu of Arc Control's own: open it in a new tab or copy its address.
- The board on the Overview shows what is in it: lines lead to the processor, graphics, memory, network adapters and drives, each with its live readings (clock, temperature, power, size or link speed). A click opens the page behind it. The boxes with the details stand below it. On phones and with a picture of your own it stays as it was.
- Overview: cores, threads and CPU power stand in one pill behind the processor's name, and the restart buttons are all at the same height.
- The Overview opens faster: its picture is far smaller and shown at once, and the hardware stands there as last seen until the box has answered.

## 5.1.41

*2026-12-24*

- In the menu looks One UI and Corner the selected entry stands on a faint tint of its group's color instead of grey, and its name is easier to read.
- Arc Control opens faster and its package is about a quarter smaller. Pages are loaded one after the other instead of all at once, and the live values of the Overview take less work on the NAS.

## 5.1.39

*2026-12-23*

- In the menu look One UI the selected entry has the same plain grey as in Corner. The bar at the edge, the name and the symbol keep the color of their group.

## 5.1.38

*2026-12-23*

- Three looks for the menu: One UI is the new default, with a color for each group; Corner marks the open page with a line round its corner, and Simple is the look so far. Choose it under Appearance.
- The tabs of Apps & Permissions, Storage Health and Settings stand in a bar of their own, with a symbol for each, and are easier to hit on a phone.
- The power reading of the CPU and the memory shows symbols instead of words. Point at it to see what is measured.
- Pause live updates, in Settings: an open page stops asking for new figures after a time without activity that you choose, and goes on with your next move. Checks, alerts and the history keep running. The default is Never.
- A power cut while Arc Control updates the loader no longer leaves a loader that does not start. The new version is written beside the installed one and takes its place in one step at the end, so the NAS starts with the complete old loader or the complete new one. From Arc 5.0.16 and Arx 2.0.16 on, the loader finishes an update that was cut off after that step by itself at the next start. This also protects the update from an older loader to one of these versions. Only an update between two older versions keeps a short moment at its end in which a power cut can leave a few files of the old version beside the new ones; run the update again then.
- An update that does not fit on the loader disk is refused before anything changes, and the message says how much room is missing.
- An update goes on when the browser is closed, the package is stopped or the job behind it ends. If it was stopped half-way after all, the next loader job finishes it first.
- Where the boot loader itself (GRUB) changed, the loader installs it at its next start.
- A power cut while the loader is rebuilt from DSM: from Arc 5.0.16 and Arx 2.0.16 on, the loader puts the build from before back or builds again by itself, and DSM starts. An older loader stays in Config Mode and asks for a build.
- Settings that Arc Control writes to the loader disk (addons, governor, power profile, notifications, a restored configuration, MAC addresses, Go back by itself, Back to the previous version) are now each written in one step: after a power cut the file is the old one or the new one, never half of it.
- Arc Control does not restart the NAS into the loader while it is updating or rebuilding it.
- With a second loader disk connected (an old stick or a copy), Arc Control always works on the one the NAS was started from. Where the loader disk is a SATA, SCSI or NVMe disk and the DSM version is based on kernel 5.10, this needs Arc 5.0.16 or Arx 2.0.16; with an older loader connect only one loader disk while you update.
- An update started right after another one ended no longer fails with "not a valid update".
- After a change to an older loader version, the message says that it has to be rebuilt before the NAS restarts.

## 5.1.16

*2026-12-18*

- Benchmark 1.9.24: on systems whose kernel measures time wrongly (seen with some Intel N-series CPUs on the DSM 4.4 kernel), the CPU scores and the CPU clock came out far too high. The benchmark now checks the time against the system and hardware clocks, warns that the results of such a run are not correct and does not submit them. The CPU clock it shows never goes above the CPU's own top clock.

## 5.1.15

*2026-12-17*

- The Arc/Arx section of the sidebar now has the loaders' own red instead of amber.

## 5.1.14

*2026-12-17*

- Notifications: if your Access Token is still registered with Discord, a note in amber now says that Discord notifications will be removed soon and how to link your Discord account in nDesk (Settings, Account), so your messages arrive in nDesk.

## 5.1.13

*2026-12-17*

- System History has a new CPU Power card: what the CPU drew, in Watts, as the average of each recording interval, and the RAM as well where the CPU reports it. The CSV export has the same columns. Nothing is recorded in a virtual machine or while recording is off. Like the rest of the history it is kept in memory and only written to the system partition every six hours, so it does not wake the disks.
- The CPU power in the Overview and System Monitor now changes together with the CPU Clock bars, and a reading that could not be taken no longer stays on screen as if it were current: it turns grey, and disappears if the next one fails too.
- The sidebar gives each section its own colour. The page you are on keeps its normal text colour and is marked with a line in its section's colour.
- In the chart legends, the name and the value sit on one line.

## 5.1.12

*2026-12-17*

- Machines with two CPUs show it, for example "2 × Intel Xeon Silver 4214", in the Overview, Hardware Info and the report, and the cores and threads count is the total of both.
- The performance and efficiency core count no longer misses cores whose threads report no clock. A two-socket Xeon with 24 cores showed 23 before.

## 5.1.11

*2026-12-16*

- Notifications go to nDesk in place of Discord, and Access Tokens registered with nDesk count as registered.
- An Intel or AMD graphics card whose Video Compute Runtime driver package is missing now says which package to install from Package Center, instead of only showing VAAPI errors. The benchmark then offers no GPU test and says the same.
- Benchmark: the GPU test tries VAAPI first and Quick Sync only as a fallback, and a GPU without a result says why.

## 5.1.10

*2026-12-15*

- Benchmark: the GPU line is shorter. It shows the clock, the firmware marks and how busy the graphics engine was, and no longer a power limit, which showed on healthy systems too.

## 5.1.9

*2026-12-15*

- New in CPU Control: **Dynamic Scaling**. On Intel processors with HWP (Speed Shift) and on AMD processors with CPPC (Ryzen 5000 and newer, Ryzen 4000 laptop processors, EPYC 7003 and newer), with a loader that boots the custom kernel, the processor picks its own clock and uses less power under load. It is on by default with the next custom kernel. The Dynamic Scaling card switches it off and on; the choice is saved in the loader and takes effect after a restart.
- The four Energy Performance Preference modes (Performance, Balanced Performance, Balanced Power, Power Saving) now sit inside the Dynamic Scaling card. Its pill shows the state, for example "Dynamic · Balanced Performance", and so does Hardware Info under CPU Scaling.
- With Dynamic Scaling on an Intel processor the CPU governor has no effect, so CPU Governor and CPU Frequency Scaling are not shown there. On AMD the governor still sets the upper limit, so it stays on the page. With Dynamic Scaling off, the governor and driver are shown as before.
- New in CPU Control: Clock Limit sets the lowest and highest CPU clock in MHz, on Intel and AMD, with Dynamic Scaling and without. It is set again after every restart, and Reset to Default gives the CPU its full range back.
- Dynamic Power Saving is now called **Smart Power**: it limits the top speed while idle and lifts it under load, and it stays within the Clock Limit.
- New: CPU power. CPU Control, the Overview and System Monitor show live in Watts what the CPU draws, and the RAM as well where the CPU reports it, read from the CPU's own energy counter. Disks, fans, the board and power supply losses are not included. Nothing is shown in a virtual machine.
- Speed settings saved before Dynamic Scaling was on show as Old Speed Settings, with a button to remove them.
- CPU Control no longer shows the No frequency driver notice in a virtual machine, where the host scales the CPU.
- An update of Arc Control keeps your CPU settings (threads, governor, turbo, Energy Performance Preference, Clock Limit and the rest). Before, every update removed them.
- Values that belong together now share one pill, with a thin line between them, for example the cores and threads of the CPU. A card's buttons sit in the same row as its pills, to their right; on a phone a page header's own row sits under the title.
- Benchmark: the single-core test now runs on the fastest core, processors with different kinds of cores show a single-core result for each kind, and the GPU test leaves the video's sound out, which saves processor time.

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
