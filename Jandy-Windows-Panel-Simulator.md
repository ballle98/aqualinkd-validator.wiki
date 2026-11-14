# Jandy Power Center emulator

Jandy published a legacy Windows AquaLink RS package under the *simulator*
name. This guide calls its `Pwrcntr.exe` application the **Jandy Power Center
emulator** because it provides the southbound RS485 master-panel side of an
AqualinkD validation setup. This is different from AqualinkD's northbound
AllButton, OneTouch, and AquaPDA browser/WebSocket interface emulators.

The Power Center emulator is useful for repeatable functional testing without a
physical AquaLink power-center board. It is not a perfect replacement for
hardware. It is reportedly slow, and some behavior such as light modes is
incomplete. Timing-sensitive results, especially PDA results, must record
whether the transport was physical or virtual.

## Obtain the Power Center emulator

1. Open Jandy's [AquaLink OneTouch product
   page](https://www.jandy.com/en/products/pool-automation/user-interfaces/aqualink-onetouch).
2. Under **Downloads**, select **AquaLink RS Simulator**. This is Jandy's
   published product name. The download is a
   Windows executable named `AquaLink_RS_Simulator.EXE`, currently listed as
   7.51 MB.
3. Download only from Jandy/Fluidra. Jandy does not publish a current Windows
   support matrix for this legacy package.

The installer can run directly under Wine on the tested x86-64 Ubuntu host. A
Windows computer or VM is not required for that Linux topology, and the package
does not need to be installed on Windows and copied into Linux. The tested Wine
procedure is below. It preserves the installer's font installation and
registration of the FarPoint button control required by the applications.

The public installer is a better dependency than an unofficial mirror, but no
redistribution license is published with the download. Do not commit or
redistribute the installer from the validator repository without permission.

The upstream context is
[AqualinkD discussion #539](https://github.com/aqualinkd/AqualinkD/discussions/539).
A 2026 user report
also confirms that the official download still installs and can expose the
Touch interface: [Where can I find the Jandy Aqualink
Simulator?](https://www.reddit.com/r/pools/comments/1t3x6ck/where_can_i_find_the_jandy_aqualink_simulator/).

## Physical RS485 setup

The known-working topology uses two USB-to-RS485 adapters:

```text
Jandy Power Center emulator -> Windows COM port -> USB/RS485 adapter
                                      A ===== A
                                      B ===== B
AqualinkD       -> Linux TTY        -> USB/RS485 adapter
```

1. Connect one adapter to Windows and one to the Linux host.
2. Connect `A` to `A` and `B` to `B`. Do not cross the pair initially.
3. Do not connect either adapter's VCC or power terminal. Follow the adapter
   manufacturer's instructions for signal ground. Isolated adapters are
   preferable when separate computers are involved.
4. If there is no traffic, try swapping A and B at one end. Vendors do not use
   A/B polarity labels consistently.
5. Select the Windows adapter's COM port in the Power Center emulator. If serial
   settings are requested, use 9600 baud, 8 data bits, no parity, and one stop
   bit.
6. On Linux, prefer the stable path under `/dev/serial/by-id/` rather than a
   changeable `/dev/ttyUSB0` name.

Example AqualinkD configuration:

```ini
serial_port=/dev/serial/by-id/usb-example-adapter
device_id=0xFF
```

For a real Jandy panel connection, use AqualinkD's [documented RS485
pinout](https://aqualinkd.github.io/docs/panelconnection.html). The Jandy cable
colors are unusual: black is Data+/A, yellow is Data-/B, green is ground, and
red is power.

## Virtual serial transport

A physical RS485 electrical layer is not required when both endpoints are
software. The Jandy application needs a Windows COM port and AqualinkD needs a
Linux TTY; a raw bidirectional byte stream can join them. The WSL/Wine setup
uses `B29231 (16 Combo)` as the common PDA and RS validation model under Wine
11.0. Forced PDA mode has passed Filter Pump and heater programming through its
AquaPalm interface. RS mode has passed Filter Pump, Aux 1-7, and Aux B1-8.
Freeze Protect activation and restoration also pass in forced PDA mode. Treat
this as a functional development environment, not as a physical-panel
performance baseline.

Use raw transport. Do not use Telnet mode: Telnet negotiation and escaping can
alter binary RS485 packet bytes.

### WSL 2 and Wine on the AqualinkD host

This is the lowest-overhead software-only topology tested so far. It runs the
32-bit Jandy Power Center program under Wine/WSLg and builds AqualinkD natively
inside the same x86-64 WSL distribution:

```text
Jandy Power Center -> Wine COM3 -> PTY <- socat -> PTY <- AqualinkD
```

The Jandy installer contains several applications. For a PDA AqualinkD test,
use `Pwrcntr.exe`, which simulates the RS master power center. Do not use
`PDA.exe` as the panel: that program simulates an AquaPalm handheld and is
another RS client.

#### Install Wine and the Power Center emulator

The Power Center emulator is a 32-bit Windows application. Install Wine and
create the prefix differently on Ubuntu 24.04 (noble) and Ubuntu 26.04
(resolute), then run the same installer on both.

Download the official installer directly from Jandy/Fluidra. This URL is the
**AquaLink RS Simulator** download linked from the Jandy product page:

<!-- markdownlint-disable MD013 -->

```bash
mkdir -p ~/Downloads
curl -L --retry 5 --retry-all-errors \
  'https://cdn.fluidrausa.com/-/media/zodiac/global/downloads/simulators/aqualink_rs_simulator.exe?rev=fa797e40b7fc4259a78c4b7de78d9233%3Fforce%3D1' \
  -o ~/Downloads/AquaLink_RS_Simulator.EXE
```

<!-- markdownlint-enable MD013 -->

##### Ubuntu 24.04 (noble)

Install the distribution's 32-bit Wine packages:

```bash
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install wine wine32:i386 wine64 socat xvfb xauth
```

Installing Wine's 32-bit dependencies used approximately 1.85 GB in the tested
Ubuntu environment. The running Power Center emulator, Wine helpers, and `socat`
used roughly 100 MB of memory, substantially less than a Windows VM.

Create a dedicated 32-bit prefix and run the installer silently inside it:

```bash
WINEARCH=win32 WINEPREFIX="$HOME/.wine-aqualink" wineboot -u
WINEPREFIX="$HOME/.wine-aqualink" \
  wine ~/Downloads/AquaLink_RS_Simulator.EXE /s
```

##### Ubuntu 26.04 (resolute)

WineHQ publishes the `resolute` suite for `amd64` only. Do **not** run
`dpkg --add-architecture i386` and do not install `wine32:i386`; Wine 11 uses
WoW64 to run the 32-bit installer inside a `win64` prefix.

WineHQ serves its signing key ASCII-armored, and apt 3.2 rejects that under a
`.key` name with `unsupported filetype` or `NO_PUBKEY 76F1A20FF987672F`.
Dearmor it first:

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://dl.winehq.org/wine-builds/winehq.key \
  | gpg --dearmor \
  | sudo tee /etc/apt/keyrings/winehq-archive.key >/dev/null
sudo chmod 0644 /etc/apt/keyrings/winehq-archive.key
```

Add the repository and install stable Wine:

```bash
sudo tee /etc/apt/sources.list.d/winehq-resolute.sources >/dev/null <<'EOF'
Types: deb
URIs: https://dl.winehq.org/wine-builds/ubuntu
Suites: resolute
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/winehq-archive.key
EOF

sudo apt-get update
sudo apt-get install --install-recommends winehq-stable socat xvfb xauth
```

The dearmored key is a binary file of about 2.3 KB, and the single `wine`
launcher reports Wine 11:

```bash
file /etc/apt/keyrings/winehq-archive.key
wine --version    # wine-11.0
```

Create the prefix without setting `WINEARCH`, then confirm the WoW64 mode:

```bash
WINEPREFIX="$HOME/.wine-aqualink" wineboot -u
grep '#arch' "$HOME/.wine-aqualink/system.reg"   # #arch=win64
```

Run the installer silently inside that prefix:

```bash
WINEPREFIX="$HOME/.wine-aqualink" \
  wine ~/Downloads/AquaLink_RS_Simulator.EXE /s
```

Wine still needs a display even when the installer is silent. With `DISPLAY`
unset the installer exits 0 and installs nothing, so a headless host must run
it under Xvfb:

```bash
xvfb-run -a env WINEPREFIX="$HOME/.wine-aqualink" \
  wine ~/Downloads/AquaLink_RS_Simulator.EXE /s
```

##### Installed layout

A `win32` prefix installs under `Program Files`; a `win64` (WoW64) prefix
redirects the 32-bit installer to `Program Files (x86)`:

```text
~/.wine-aqualink/drive_c/Program Files (x86)/Alwin32/   # win64/WoW64 prefix
~/.wine-aqualink/drive_c/Program Files/Alwin32/         # win32 prefix
```

The validator probes `Program Files (x86)` first, then `Program Files`, and
falls back to the old path in its error message
(`ballle98/aqualinkd-validator#23`). A nonstandard installation can set
`power_center_executable` and `simio_executable` explicitly.

The `/s` installation registers `btn32a20.ocx` automatically. This is preferable
to treating the installer as an archive because merely extracting its files
would omit that registration. Do not add the installer or installed files to
the validator repository; the package has no published redistribution license.

Routine first-run Wine OLE/RPC diagnostics can appear even when Power Center
starts successfully. A missing-class dialog from the application generally
means the installation or OCX registration did not complete in this same Wine
prefix. It can be repaired manually with the command below; use the directory
that actually exists:

```bash
WINEPREFIX="$HOME/.wine-aqualink" wine regsvr32 \
  "$HOME/.wine-aqualink/drive_c/Program Files (x86)/Alwin32/btn32a20.ocx"
```

#### Create the local virtual RS485 cable

Start one `socat` process with a PTY at each end:

```bash
socat -d -d \
  PTY,link=/tmp/jandy-panel,raw,echo=0,mode=666 \
  PTY,link=/tmp/aqualinkd-panel,raw,echo=0,mode=666
```

Leave it running. Its startup output prints the two allocated `/dev/pts/N`
paths. Resolve them in another terminal:

```bash
readlink -f /tmp/jandy-panel
readlink -f /tmp/aqualinkd-panel
```

The PTY numbers change whenever `socat` is restarted. Map Wine COM3 directly
to the first resolved `/dev/pts/N` path. Avoid leaving COM3 pointed through an
intermediate `/tmp` symlink; the tested Wine setup did not reliably open that
nested mapping.

For example, if `/tmp/jandy-panel` resolves to `/dev/pts/6`:

```bash
WINEPREFIX="$HOME/.wine-aqualink" wine reg add \
  'HKLM\Software\Wine\Ports' /v COM3 /d /dev/pts/6 /f
unlink ~/.wine-aqualink/dosdevices/com3 2>/dev/null || true
ln -s /dev/pts/6 ~/.wine-aqualink/dosdevices/com3
```

Keep this order. Updating the Wine registry after replacing the DOS-device
link produced a silent COM3 endpoint in testing. The validator workspace
helper updates the registry first and restores the previous registry and link
targets during cleanup.

Use the second resolved path directly in the temporary AqualinkD configuration.
Following a user-owned `/tmp` symlink from a root AqualinkD process can be
rejected by Linux protected-symlink handling. For example:

```ini
listen_address=http://127.0.0.1:8081
serial_port=/dev/pts/12
web_directory=/home/USER/git/AqualinkD/web/
panel_type=PD-16 Combo
device_id=0x60
sync_panel_time=no
```

`device_id=0x60` is important when forcing B29231 into its PDA/AquaPalm path.
Disable panel-time synchronization because AquaPalm does not expose the full
PDA clock-setting menu. With
`device_id=0xFF`, Power Center completed one startup probe sweep while
AqualinkD was auto-configuring, then stopped before AqualinkD claimed the PDA
address. The fixed ID lets AqualinkD acknowledge the first `0x60` probe.

#### Build AqualinkD

Build the native WSL binary:

```bash
cd ~/git/AqualinkD
make -j"$(nproc)" amd64
```

The validator starts Power Center and Simio itself. For manual diagnosis, the
`NO_SLEEP_DELAYS` argument used by the installed Windows shortcut can be passed
directly:

```bash
cd "$HOME/.wine-aqualink/drive_c/Program Files (x86)/Alwin32"
WINEPREFIX="$HOME/.wine-aqualink" wine ./Pwrcntr.exe NO_SLEEP_DELAYS
```

Use `Program Files` instead of `Program Files (x86)` on a `win32` prefix.

Start Jandy's Power Center I/O simulator manually only when diagnosing the
visible applications outside a managed validator run:

```bash
WINEPREFIX="$HOME/.wine-aqualink" wine ./Simio.exe
```

`Pwrcntr.exe` supplies the RS485 power-center conversation. `Simio.exe`
supplies environmental inputs such as Air, Water, and Solar temperature; it
does not replace `Pwrcntr.exe`.

#### Automate model, COM port, and panel power

The validator repository includes an open-source 32-bit Win32 helper that
controls the standard `Pwrcntr.exe` menus by their displayed text. It does not
call Jandy DLLs, use screen coordinates, or require AutoHotkey. Tagged
validator releases publish the executable and its SHA-256 checksum; contributors
can instead build it with MinGW:

```bash
sudo apt-get install gcc-mingw-w64-i686
make -C ~/git/aqualinkd-validator/contrib/power-center-helper package
cd ~/git/aqualinkd-validator/contrib/power-center-helper/build
sha256sum --check pwrcntr-control.exe.sha256
```

Add the automation profile to `aqualinkd-validator.yaml`:

```yaml
schema: 1
power_center:
  helper: ~/git/aqualinkd-validator/contrib/power-center-helper/build/pwrcntr-control.exe
  wine_prefix: ~/.wine-aqualink
  model: "B29231 (16 Combo)"
  port: COM3
  startup_timeout: 30s
```

The executable paths default to `Pwrcntr.exe` and `Simio.exe` in the standard
Alwin32 installation directory under `wine_prefix`. A nonstandard installation
can set `power_center_executable` and `simio_executable` explicitly.

#### Power Center models and protocols

The tested Alwin32 package exposes 15 Power Center models. A complete
`rs485mon -p -1 -a` poll-cycle capture was run against every model on
2026-09-19. All models reported panel revision `T.0.1`.

The ID column records the address selected by `rs485mon` for each AqualinkD
interface, plus other protocol families observed in the poll cycle. `AB` is
AllButton, `AP` is the AquaPalm/PDA protocol, `OT` is OneTouch, `AQT` is
AquaLink Touch, and `iAQ` is the local iAquaLink RS protocol. An `alt` entry is
an alternative operating mode, not another interface to enable concurrently.

| Power Center menu model | Reported panel type | Protocol result | Observed protocols and usable device IDs |
| --- | --- | --- | --- |
| `B29221 (8 Combo)` | `RS-8 Combo` | Full RS | AB `0x0b`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `B29222 (6 Combo)` | `RS-6 Combo` | Full RS | AB `0x0b`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `B29223 (4 Combo)` | `RS-4 Combo` | Full RS | AB `0x0b`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `B29224 (8 Only)` | `RS-8 Only` | Full RS | AB `0x0a`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `B29225 (6 Only)` | `RS-6 Only` | Full RS | AB `0x0b`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `B29226 (4 Only)` | `RS-4 Only` | Full RS | AB `0x0b`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `B29227 (Dual Equ 2/6)` | `RS-2/6 Dual` | Full RS | AB `0x08`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `B29230 (12 Combo)` | `RS-12 Combo` | Full RS | AB `0x0b`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `B29231 (16 Combo)` | `RS-16 Combo` | Full RS | AB `0x0b`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `B29232 (12 Only)` | `RS-12 Only` | Full RS | AB `0x0b`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `B29233 (16 Only)` | `RS-16 Only` | Full RS | AB `0x0b`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `B29234 (Dual Equ 2/10)` | `RS-2/10 Dual` | Full RS | AB `0x0b`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `B29235 (Dual Equ 2/14)` | `RS-2/14 Dual` | Full RS | AB `0x0a`; RSSA `0x48`; OT `0x40-0x43` (polled); AQT `0x30`; iAQ `0xa0`*; AP `0x60` alt |
| `E260808 (PD 8 Combo)` | `PD-8 Combo` | PDA/AquaPalm only | AP `0x60` |
| `E260809 (PD 8 Only)` | `PD-8 Only` | PDA/AquaPalm only | AP `0x60` |

\* AqualinkD derives iAquaLink ID `0xa0` from AquaLink Touch ID `0x30` when
`enable_iaqualink=yes`; `rs485mon` recommends the option rather than printing a
separate `extended_device_id2`. This enables the local RS485 protocol and does
not connect AqualinkD to Jandy's cloud service. The table records observed
address/protocol availability; it does not claim that every operation on every
interface has been functionally validated.

Every B292xx model polled the AllButton, RSSA, OneTouch, and AquaLink Touch
address ranges. With unused addresses, `rs485mon` recommended an AllButton ID,
`rssa_device_id=0x48`, `extended_device_id=0x30`, and
`enable_iaqualink=yes`. `B29231 (16 Combo)` is the most capable general RS
validation target because it exposes the largest Combo circuit set. A known
working configuration is:

```ini
panel_type=RS-16 Combo
device_id=0x0b
rssa_device_id=0x48
extended_device_id=0x30
enable_iaqualink=yes
```

These protocols are complementary and operate concurrently. AllButton remains
the required primary protocol, RSSA accelerates heater setpoints and RS-16
status, and AquaLink Touch supplies extended functions. The validator's RS
Power Center suites use this recommended profile by default. Pass
`--rs-protocol-profile allbutton` when intentionally isolating the AllButton
path.

Use `enable_iaqualink=yes` for the normal full RS Power Center profile when
`extended_device_id` is an AquaLink Touch ID such as `0x30`. AqualinkD then
also claims the corresponding iAquaLink ID (`0xa0` for `0x30`). Use
`enable_iaqualink=no` for forced PDA/AquaPalm tests, for an intentionally
AllButton-only test, or for another protocol-isolation test such as `rs-time`.

`B29231 (16 Combo)` also polls PDA address `0x60`. The validator therefore uses
it as the default for both protocol families: PDA targets force
`panel_type=PD-16 Combo`, `device_id=0x60`, disable the RS-only protocol IDs,
and set `sync_panel_time=no`; RS targets apply the full multi-protocol settings
above. In PDA mode the emulated handheld identifies itself as AquaPalm and has
the reduced AquaPalm menu tree described below.

The E26080x models only recommended PDA `device_id=0x60` and expose the same
reduced AquaPalm menus. Keep `E260808 (PD 8 Combo)` as an explicit option for a
test that specifically needs Pwrcntr's PDA-only power-center model. The
validator automatically changes the forced identity to `PD-8 Combo`; the model
does not add menu coverage.

The B29231 PDA fast suite passes. A complete PDA composite currently exposes
three interoperability failures while still restoring equipment safely:

- Aux 2 and Aux 3 did not remain enabled after the 17-control Equipment Status
  setup settled;
- a command issued after one sleep/probe transition could not find the
  `EQUIPMENT ON/OFF` menu; and
- switching B29231 to Service mode left AqualinkD's PDA status at `Ready`.

These remain test failures rather than declared AquaPalm limitations because
the operations are expected to work and may identify AqualinkD defects. The
AquaPalm clock-setting and `SYSTEM SETUP / FREEZE PROTECT` menu omissions are
different: those menu capabilities are not implemented by this emulator and
are recorded as not applicable.

##### Automated validator workflow

With `socat` running, execute a Power Center suite. Do not start `Pwrcntr.exe`,
`Simio.exe`, or a separate AqualinkD process; the validator supervises them:

```bash
sudo ~/git/aqualinkd-validator/.venv/bin/aqualinkd-validator run \
  --mode jandy-power-center \
  --panel-read-write \
  --aqualinkd ~/git/AqualinkD/release/aqualinkd-amd64 \
  --config /tmp/aqualinkd-wsl.conf \
  --site-config /tmp/aqualinkd-validator.yaml \
  pda-power-center-full
```

The default managed session launches `Pwrcntr.exe` and `Simio.exe` on a fresh
Xvfb display. The applications remain visible to the native Win32 helper but
cannot take focus or receive keyboard and mouse input from the regular desktop.
On WSLg, `/tmp/.X11-unix` can be a read-only mount without the sticky bit Xvfb
requires. The validator detects that topology and uses an isolated loopback TCP
display protected by a per-run MIT-MAGIC-COOKIE instead.

To watch the automation for debugging, place the managed windows on the current
desktop:

```bash
sudo --preserve-env=DISPLAY,XAUTHORITY \
  ~/git/aqualinkd-validator/.venv/bin/aqualinkd-validator run \
  --mode jandy-power-center \
  --power-center-display desktop \
  --panel-read-write \
  --aqualinkd ~/git/AqualinkD/release/aqualinkd-amd64 \
  --config /tmp/aqualinkd-wsl.conf \
  --site-config /tmp/aqualinkd-validator.yaml \
  pda-power-center-full
```

Use `--external-power-center` to attach to manually started emulator windows.
This compatibility mode does not provide managed display isolation or process
cleanup.

Each managed run locks its Wine prefix and allocates its own display. Concurrent
PDA and RS runs therefore require separate Wine prefixes, COM/PTY pairs,
AqualinkD configurations, HTTP ports, and site profiles. Attempting to reuse a
Wine prefix fails immediately so one helper cannot attach to another run's
emulator.

Before every serialized member, the validator selects the requested model and
port, observes the AqualinkD-side TTY, establishes a verified off-to-on power
cycle, and then starts AqualinkD. The service member drives and verifies Auto,
Service, and Time-Out modes and always restores Auto during cleanup. The Freeze
Protect member drives Air from 80°F to 34°F, verifies active Freeze Protect,
restores 80°F, and verifies the panel's delayed release. Its unconditional
cleanup also restores Air to 80°F. When the validator runs as root, it executes
Wine as the owner of the configured prefix. `power-center.json` records the
helper checksum, Wine version, every setup, mode, and temperature command,
diagnostics, and serial-observed power state. Setup fails before AqualinkD
starts if the Power Center window is absent, a menu choice is invalid, or
traffic does not confirm power-on.

The AquaPDA menu target performs a bounded, read-only structural traversal; it
does not select every configurable value. The tested `Pwrcntr.exe` reports its
firmware-screen interface as **AquaPalm** when B29231 is forced into PDA-16
mode. Its nine-screen menu tree does not contain the newer
PDA `SYSTEM SETUP / FREEZE PROTECT` path, so the validator records those checks
as an explicit AquaPalm coverage limitation and does not claim that the Freeze
Protect setpoint was observed. Against a reported PDA interface, the same test
requires `SYSTEM SETUP`, the `FREEZE PROTECT` screen, and a parseable displayed
setpoint. Use the physical-panel target to cover those newer PDA-only menus.

The following manual menu procedure remains useful for recovery and diagnosis.
It is an alternative to helper-controlled startup, not an additional step in
an automated validator run.

In Power Center, select:

1. **Model -> B29231 (16 Combo)**
2. **Comm Port -> COM3**
3. **Switch Power**

`Switch Power` is a direct menu command, not a dropdown. Click the menu text
itself or press `Alt+S`. To restart the simulated panel, invoke it once to turn
power off and again to turn power on.

Start AqualinkD before powering up the simulated panel so it is already waiting
for the first probe:

```bash
cd ~/git/AqualinkD
sudo ./release/aqualinkd-amd64 -d -vv -m \
  -c /tmp/aqualinkd-wsl.conf
```

A successful startup includes messages equivalent to:

```text
Got probe on '0x60' Standard Protocol
Panel REV T.0.1 from PDA
Starting programming thread 'Init PDA'
```

The following request should eventually report `"status":"Ready"`, panel type
`PDA-16 Combo`, and version `T.0.1`:

```bash
curl http://127.0.0.1:8081/api/status
```

To confirm whether Power Center actually opened COM3, inspect both endpoints:

```bash
lsof /dev/pts/6 /dev/pts/12
```

The Power Center process and `wineserver` should hold the Wine-side PTY, while
AqualinkD and `socat` hold their respective endpoints.

#### Known WSL/Wine limitations

- Power Center does not generate the physical panel's periodic natural PDA
  wake. The Power Center sleep suite therefore validates command-driven STATUS
  retry and resumed-probe transitions rather than the natural wake duty cycle.
- PTY allocation is dynamic. Re-resolve both paths and update COM3 and the
  AqualinkD configuration after restarting `socat`.
- PTYs do not implement FTDI low-latency ioctls. AqualinkD logs a harmless
  `Inappropriate ioctl for device` warning for this virtual transport.
- Wine serial diagnostics can be enabled by launching Power Center with
  `WINEDEBUG=+comm`. They are extremely verbose.
- Functional testing is useful, but timing measurements over Wine and PTYs are
  not equivalent to measurements on a physical RS485 bus.

### macOS development hosts

macOS has no direct equivalent of WSL. The closest match to the tested setup is
to keep the entire Linux topology together in an x86-64 Ubuntu virtual machine:

```text
macOS
  -> x86-64 Ubuntu VM
       -> Pwrcntr.exe under Wine -> COM3 -> PTY
       -> socat PTY bridge
       -> AqualinkD and aqualinkd-validator -> PTY
```

This topology is expected to preserve the Linux paths, Wine COM mapping, and
validator behavior described above, but it has not yet passed the validator
suites and is not a supported or timing-reference environment. The guest needs
a graphical session for the visible Power Center window. Keep Wine, both PTY
endpoints, AqualinkD, and the validator inside the same guest; splitting them
between macOS and the VM introduces a second serial transport that the tested
procedure does not cover.

On an Intel Mac, use an x86-64 Ubuntu guest and follow the WSL procedure inside
the guest, omitting only the WSL-specific host and networking details. On an
Apple Silicon Mac, an x86-64 Ubuntu guest requires CPU emulation rather than
ordinary ARM virtualization. An ARM64 Ubuntu guest combined with Intel binary
translation and Wine is a materially different stack and has not been tested.

Wine is also available directly on macOS, and Homebrew packages `socat` and the
MinGW cross-compiler. Native Wine is not yet an equivalent documented path,
however:

- Current Wine uses the new WoW64 architecture for 32-bit Windows applications.
  Do not copy the Ubuntu 24.04 `WINEARCH=win32` prefix command to macOS; pure
  32-bit prefixes are deprecated and unsupported in the new mode. See the
  [Wine 11.0 release
  notes](https://list.winehq.org/hyperkitty/list/wine-announce%40list.winehq.org/2026/1/).
- The installer, FarPoint OCX registration, visible Power Center window,
  `pwrcntr-control.exe`, and a Wine COM mapping to a macOS PTY have not been
  validated together.
- AqualinkD still has Linux-specific build and runtime dependencies, so running
  Power Center under native macOS Wine does not provide the same single-host
  environment.

Before promoting either Mac topology from experimental to tested, verify the
installer and OCX registration, helper menu control, bidirectional COM-to-PTY
traffic, serial-verified power cycling, and `pda-power-center-full`. Record the
Mac CPU architecture, macOS and Wine versions, VM or translation layer, and
whether the transport is virtual or physical with the resulting artifacts.

### Serial port to raw TCP

The Wine-side PTY can be transported to AqualinkD on another Linux system when
local execution is not desired. On the WSL/Wine host, replace the PTY-to-PTY
bridge with a raw TCP listener:

```bash
socat -d -d \
  PTY,link=/tmp/jandy-panel,raw,echo=0,mode=666 \
  TCP-LISTEN:7000,reuseaddr
```

Map Wine COM3 directly to the resolved `/dev/pts/N` path as described above.
On the AqualinkD host, create the receiving PTY:

```bash
socat -d -d \
  PTY,link=/tmp/aqualinkd-panel,raw,echo=0,mode=660 \
  TCP:WINDOWS_OR_WSL_HOST:7000
```

Configure AqualinkD with the resolved receiving `/dev/pts/N` path and
`device_id=0x60` for the PDA model.

WSL 2 uses NAT networking by default. A remote machine generally cannot reach
the WSL address through the Windows LAN address without WSL mirrored
networking or an explicit Windows port-forward and firewall rule. This is not
needed when Wine and AqualinkD both run in the same WSL distribution.

Raw TCP has no authentication, encryption, packet boundaries, or reconnect
management. Restrict port 7000 to loopback or a trusted private network, and
use an authenticated tunnel across untrusted networks.

### Alternative: Windows VM on the Linux AqualinkD host

When the Jandy Power Center emulator runs in a QEMU/KVM Windows VM on the same
Linux host, give the VM an emulated serial port backed by a host
pseudo-terminal. Windows sees a normal COM port, so no third-party Windows
virtual-COM driver is needed.

For a libvirt VM, add a serial device while the VM is shut down. The relevant
domain XML is:

```xml
<serial type="pty">
  <target port="0"/>
</serial>
```

After the VM starts:

1. Confirm the new COM port in Windows Device Manager and select it in the
   Power Center emulator.
2. Inspect the live domain XML for the serial device's generated
   `/dev/pts/N` source path.
3. Generate the validator's AqualinkD configuration with that path as
   `serial_port`.

Example live XML after startup:

```xml
<serial type="pty">
  <source path="/dev/pts/7"/>
  <target port="0"/>
</serial>
```

The PTY number can change whenever the VM starts. The validator should discover
the live path instead of persisting the example value. Libvirt documents PTY,
raw TCP client/server, and Unix-socket serial backends in its [domain XML
reference](https://www.libvirt.org/formatdomain.html#consoles-serial-parallel-channel-devices).

QEMU can alternatively expose the VM serial port directly through a raw TCP
socket. Its [character-device
documentation](https://www.qemu.org/docs/master/system/invocation.html#hxtool-5)
documents two-way socket backends and the `nodelay` option.

## Manual startup and validation

Use this procedure only for diagnosis without validator process supervision.
Start components in this order so every receiving endpoint exists before the
Power Center emulator begins polling:

1. PTY/TCP bridge, if used.
2. Windows virtual-COM bridge, if used.
3. Jandy Power Center emulator, with emulated power still off.
4. AqualinkD in the foreground.
5. Switch on the simulated panel so AqualinkD sees its first probe.

Example foreground AqualinkD invocation:

```bash
sudo aqualinkd -d -vv -c /path/to/generated-aqualinkd.conf
```

Confirm that:

- the Power Center emulator opens the selected COM port;
- AqualinkD remains running and receives serial packets;
- AqualinkD acknowledges the configured device ID;
- `/api/status` and `/api/devices` become available; and
- one simple HTTP action produces the expected serial and status changes.

Run this minimal functional probe before using the setup for programming or
PDA timing tests. Stop the manually started AqualinkD process before invoking
the validator. The automated workflow instead configures and power-cycles
Power Center first, verifies serial traffic, and then starts its supervised
AqualinkD child.

## Recorded and recommended provenance

An automated Power Center run currently records:

- validator version and AqualinkD binary identity and hash;
- source revision, configuration fingerprint, host, and selected serial path;
- requested Power Center model and COM port;
- helper path and SHA-256, Wine version, and every helper command result and
  duration; and
- serial-observed initial and final Power Center state.

`power-center.json` contains the helper-specific evidence, while the run
manifest contains the SUT and environment identity. Preserve both with the
ordinary logs and scenario artifacts.

For repeatable comparisons, also record externally managed details that the
validator cannot currently discover:

- Jandy installer/package hash and displayed panel model/revision;
- Wine version or Windows version and whether Windows is physical or virtual;
- transport type: physical RS485, direct VM PTY, or TCP-backed virtual COM;
- virtual serial, hypervisor, bridge, and adapter versions;
- configured serial settings;
- whether TCP crossed a host, VM-only, or external network;
- observed disconnects, buffering, or reconnects.

Add those details to the run notes until the site profile and manifest provide
explicit fields for them. Power Center mode does not yet produce packet-level
serial PCAPNG; its monotonic timeline covers process and scenario events.

Virtual serial transport can change buffering and byte timing. Treat functional
results as valid once the topology is proven, but do not treat timing results as
equivalent to a physical RS485 bus without comparison measurements.
