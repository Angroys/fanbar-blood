# fanbar-blood: a FanBar alternative in Blood for macOS temperatures and fan speeds

fanbar-blood is a partial port of the core of [FanBar](https://github.com/helson-lin/FanBar), written only in [Blood](https://github.com/anomalyco/blood), that shows temperatures, fan speeds and CPU, memory and GPU load in the macOS menu bar alongside a guarded command line fan tool. It is part of Mac on Blood for Apple silicon Mac users running macOS 15 who want a lighter sensor monitor and CLI compatible with FanBar's status output and CSV logs. Building it needs Blood 0.0.23 and the Xcode Command Line Tools, and Macs without fans show temperatures only. Blood is a pre-alpha language, this first version is not a full copy of FanBar yet, and its fan control writes use an undocumented Apple interface that can damage your Mac and has never been tested on real fans.

Needs macOS 15 on Apple silicon, Blood 0.0.23 and the Xcode Command Line Tools.

```sh
blood test
blood build fanbar.main -o fanbar-blood
./fanbar-blood                          # menu bar item, read only
./fanbar-blood status [--json]          # mode, fans and temperatures
./fanbar-blood temps                    # CPU, GPU and SSD only
./fanbar-blood preset list
./fanbar-blood sensors                  # every sensor, unfiltered
./fanbar-blood curve --preset balanced  # what a curve would do, read only
./fanbar-blood control --simulate --preset balanced   # try control on a made-up SMC
```

Macs without fans show temperatures only.

`status`, `temps`, `preset`, `mode`, `help`, `version` and their options follow FanBar's own tool: the
same text, JSON fields and exit codes. `preset set` and `mode` are understood but refused (exit code 1),
because switching needs FanBar's signed control service.

The menu shows temperatures, fans, and CPU, memory and GPU load. It also sets what the menu bar shows
(icon only at first, as in FanBar), the temperature unit, and a CSV log with FanBar's columns and
file names in `~/Library/Application Support/fanbar-blood/Logs`. The log's other settings use FanBar's
keys, for example:

```sh
defaults write dev.mor.fanbar-blood fanbar.temperatureLog.intervalSeconds -int 30  # 2, 5, 10, 30 or 60
defaults write dev.mor.fanbar-blood fanbar.temperatureLog.newLogPolicy onStartup   # never, onStartup, daily
defaults write dev.mor.fanbar-blood fanbar.temperatureLog.directoryPath /some/folder
```

> **Not a full copy yet.** This first version does part of what FanBar does. The goal is an exact copy, and the missing parts
> are listed below.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Fan control

**Warning: this uses an undocumented Apple interface and can damage your Mac. It has only been
tested against a simulated SMC, never on real fans, and Blood's authors call the language
pre-alpha.** Quit other fan tools first.

```sh
sudo ./fanbar-blood control --enable-fan-writes --preset silent
sudo ./fanbar-blood control --enable-fan-writes --curve 45:0,60:30,85:100
sudo ./fanbar-blood control --enable-fan-writes --rpm 3000
sudo ./fanbar-blood restore --enable-fan-writes
```

- Targets are clamped to the minimum and maximum that the SMC reports for each fan.
- The fans go back to macOS on Ctrl-C, Ctrl-Z, other termination signals, any error, before
  sleep, after about 30 seconds without a temperature, and if something else takes them.
- Control starts a second process, the watchdog, which hands the fans back if the first one crashes
  or gets `kill -9`. If both are killed at once, run `restore`.

## Differences from FanBar

- 0 % means the fan's minimum speed. FanBar stops the fan.
- Any SMC error ends control. FanBar retries.
- Control runs in a terminal as root instead of in a privileged helper.
- The command line tool reads the sensors itself instead of asking the app.
- With only the icon shown, sensors are read when the menu opens or the log runs. Nothing is read
  while the display sleeps.
- Old log files are never removed. FanBar moves them to the Trash after 30 days.

Missing: fan control from the menu, the privileged helper, curve editor and saved custom presets,
startup preset, automatic hand-back timer, panel and settings window, charts, temperature and memory
alerts, the two-line menu bar text, separate items for CPU, memory, GPU and power, load per core, disks,
top apps, external drive, NVMe SMART and fallback battery temperatures, icon styles, shortcuts, onboarding, compatibility reports, Raycast and widget extensions, translations, updater,
app bundle and open at login.

## What was tested

- Unit tests cover the curves, clamping, the list of writable keys and every hand-back path, all on
  a simulated SMC. `self-test` stops simulated runs with eight signals, `kill -9` included.
- Reading works on two Apple silicon Macs, one with a fan. `smoke` ran the hidden menu bar item.
- **Never tried:** any real fan write, how the visible menu bar item and menu look, real sleep and
  Intel Macs.

Memory after 60 seconds was 10.8 to 10.9 MB against 12.7 MB for FanBar 0.16.0, and CPU time 0.2 to
0.4 s against 0.7 to 0.9 s (two hidden runs each, both reading every 2 seconds). FanBar was built
with its updater, windows, notifications and helper connection switched off. It still does more: it
keeps history and samples more of the system.

## Credit

[GPL-3.0](LICENSE) only. FanBar is Copyright 2024-2026 Jarin He. The fan mode work by Alexander
Goodkind and the sensor names from Stats by Serhiy Mytrovtsiy are under the MIT license; see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Questions

### Can fanbar-blood replace FanBar on macOS?

No, this first version is written in pre-alpha Blood and covers only part of what FanBar does. It is missing menu-based fan control, the privileged helper, saved custom presets, a curve editor, panel and settings windows, charts, temperature and memory alerts, separate system metric items, disk and per-core stats, Raycast and widget extensions, an app bundle, and open at login. Real fan writes, real sleep, Intel Macs, and how the visible menu bar item looks have never been tested.

### Is fanbar-blood fan control safe to use compared to FanBar?

No, the README warns that fan control uses an undocumented Apple SMC interface, can damage your Mac, and has only been tested against a simulated SMC rather than real fans. Control runs as root with --enable-fan-writes, clamps targets to SMC limits, and starts a watchdog process to hand fans back to macOS on signals, errors, sleep, or crashes. Even with those guards, Blood is pre-alpha and real fan writes have never been tried.

### How much memory and CPU does fanbar-blood use compared to FanBar?

In measurements by this project across two hidden 60-second runs reading every 2 seconds, fanbar-blood used 10.8 to 10.9 MB of memory and 0.2 to 0.4 s of CPU time versus 12.7 MB and 0.7 to 0.9 s for FanBar 0.16.0. FanBar was built with its updater, windows, notifications and helper connection switched off for that comparison, though it still keeps history and samples more of the system.
