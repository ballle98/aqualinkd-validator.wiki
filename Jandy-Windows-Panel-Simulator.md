# Jandy Windows panel simulator

Jandy published a legacy Windows AquaLink RS panel simulator that can provide
the controller side of an AqualinkD validation setup. This is different from
AqualinkD's browser-based AllButton, OneTouch, and PDA user-interface
simulators: the Jandy program acts as the RS master panel to which AqualinkD
connects.

The Jandy simulator is useful for repeatable functional testing without a
physical AquaLink power-center board. It is not a perfect replacement for
hardware. It is reportedly slow, and some behavior such as light modes is
incomplete. Timing-sensitive results, especially PDA results, must record
whether the transport was physical or virtual.

## Obtain and install the simulator

1. Open Jandy's [AquaLink OneTouch product
   page](https://www.jandy.com/en/products/pool-automation/user-interfaces/aqualink-onetouch).
2. Under **Downloads**, select **AquaLink RS Simulator**. The download is a
   Windows executable named `AquaLink_RS_Simulator.EXE`, currently listed as
   7.51 MB.
3. Run the installer on a Windows computer or Windows VM and follow its setup
   wizard.
4. Download only from Jandy/Fluidra. Check the downloaded file with Windows
   Security before running it. Jandy does not publish a current Windows support
   matrix for this legacy package.

The public installer is a better dependency than an unofficial mirror, but no
redistribution license is published with the download. Do not commit or
redistribute the installer from the validator repository without permission.

The upstream context is [AqualinkD discussion
#539](https://github.com/aqualinkd/AqualinkD/discussions/539). A 2026 user report
also confirms that the official download still installs and can expose the
Touch interface: [Where can I find the Jandy Aqualink
Simulator?](https://www.reddit.com/r/pools/comments/1t3x6ck/where_can_i_find_the_jandy_aqualink_simulator/).

## Physical RS485 setup

The known-working topology uses two USB-to-RS485 adapters:

```text
Jandy simulator -> Windows COM port -> USB/RS485 adapter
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
5. Select the Windows adapter's COM port in the Jandy simulator. If serial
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
below has completed PDA initialization against the `E260808 (PD 8 Combo)`
model, reported panel revision `T.0.1`, and reached AqualinkD API status
`Ready`. It has also subsequently experienced a simulator communication error,
so treat this as a useful development setup rather than a proven continuous
test environment.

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

#### Install Wine and copy the simulator

The simulator is a 32-bit Windows application. On Ubuntu 24.04 under WSL 2:

```bash
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install wine wine32:i386 wine64 socat
```

Installing Wine's 32-bit dependencies used approximately 1.85 GB in the tested
Ubuntu environment. The running panel simulator, Wine helpers, and `socat`
used roughly 100 MB of memory, substantially less than a Windows VM.

Install the official Jandy package on Windows, then copy the complete
`C:\Program Files (x86)\Alwin32` directory into WSL. Keep all DLL, OCX, button,
and executable files together. For example:

```bash
mkdir -p ~/.local/share/aqualink-simulator
cp -a "/mnt/c/Program Files (x86)/Alwin32" \
  ~/.local/share/aqualink-simulator/
```

If the simulator is installed on another Windows computer, copy the same
directory with SMB, `scp`, or another private file-transfer method. Do not add
these files to the validator repository; the simulator has no published
redistribution license.

Create a dedicated 32-bit Wine prefix and register the FarPoint button control
used by the applications:

```bash
WINEARCH=win32 WINEPREFIX="$HOME/.wine-aqualink" wineboot -u
cd ~/.local/share/aqualink-simulator/Alwin32
WINEPREFIX="$HOME/.wine-aqualink" wine regsvr32 ./btn32a20.ocx
```

Routine first-run Wine OLE/RPC diagnostics can appear even when Power Center
starts successfully. A missing-class dialog from the application generally
means `btn32a20.ocx` was not registered in this same Wine prefix.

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
unlink ~/.wine-aqualink/dosdevices/com3 2>/dev/null || true
ln -s /dev/pts/6 ~/.wine-aqualink/dosdevices/com3
WINEPREFIX="$HOME/.wine-aqualink" wine reg add \
  'HKLM\Software\Wine\Ports' /v COM3 /d /dev/pts/6 /f
```

Use the second resolved path directly in the temporary AqualinkD configuration.
Following a user-owned `/tmp` symlink from a root AqualinkD process can be
rejected by Linux protected-symlink handling. For example:

```ini
listen_address=http://127.0.0.1:8081
serial_port=/dev/pts/12
web_directory=/home/USER/git/AqualinkD/web/
panel_type=PD-8 Combo
device_id=0x60
```

`device_id=0x60` is important with the tested PDA simulator. With
`device_id=0xFF`, Power Center completed one startup probe sweep while
AqualinkD was auto-configuring, then stopped before AqualinkD claimed the PDA
address. The fixed ID lets AqualinkD acknowledge the first `0x60` probe.

#### Start Power Center and AqualinkD

Build the native WSL binary:

```bash
cd ~/git/AqualinkD
make -j"$(nproc)" amd64
```

Start Power Center. The `NO_SLEEP_DELAYS` argument is used by the installed
Windows shortcut:

```bash
cd ~/.local/share/aqualink-simulator/Alwin32
WINEPREFIX="$HOME/.wine-aqualink" wine ./Pwrcntr.exe NO_SLEEP_DELAYS
```

In Power Center, select:

1. **Model -> E260808 (PD 8 Combo)**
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
`PDA-8 Combo`, and version `T.0.1`:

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

- The tested session completed initialization and reached `Ready`, but later
  displayed a simulator communication error. The cause has not yet been
  isolated.
- PTY allocation is dynamic. Re-resolve both paths and update COM3 and the
  AqualinkD configuration after restarting `socat`.
- PTYs do not implement FTDI low-latency ioctls. AqualinkD logs a harmless
  `Inappropriate ioctl for device` warning for this virtual transport.
- Wine serial diagnostics can be enabled by launching Power Center with
  `WINEDEBUG=+comm`. They are extremely verbose.
- Functional testing is useful, but timing measurements over Wine and PTYs are
  not equivalent to measurements on a physical RS485 bus.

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

When the Jandy simulator runs in a QEMU/KVM Windows VM on the same Linux host,
give the VM an emulated serial port backed by a host pseudo-terminal. Windows
sees a normal COM port, so no third-party Windows virtual-COM driver is needed.

For a libvirt VM, add a serial device while the VM is shut down. The relevant
domain XML is:

```xml
<serial type="pty">
  <target port="0"/>
</serial>
```

After the VM starts:

1. Confirm the new COM port in Windows Device Manager and select it in the
   Jandy simulator.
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

### Native or remote Windows: com0com plus raw TCP

For Windows running on a separate physical or virtual machine, the open-source
[com0com](https://com0com.sourceforge.net/) project can create a virtual
null-modem pair. Its `com2tcp` utility connects one side of that pair to a raw
TCP socket.

The upstream signed com0com release is from 2017. Current Windows 10/11 driver
signature, Secure Boot, or Memory Integrity policies may reject it. Do not
disable Windows security controls on a general-purpose workstation merely to
install it; prefer a disposable VM or a currently maintained signed virtual
serial product if the upstream driver is rejected.

Create or rename a pair so that the Jandy program gets a conventional COM
name, for example `COM10`, while `com2tcp` uses the other endpoint, `CNCB0`.
Using com0com's **Setup Command Prompt**:

```text
change CNCA0 PortName=COM10
list
```

On Linux, create a PTY and a raw TCP listener. The example listener must be
restricted by host firewall rules to the Windows host or a private VM network:

```bash
sudo socat -d -d \
  PTY,link=/run/aqualinkd-jandy,raw,echo=0,mode=660 \
  TCP-LISTEN:5000,reuseaddr
```

On Windows, connect the other virtual endpoint to the Linux host without the
`--telnet` option:

```powershell
com2tcp --ignore-dsr --baud 9600 \\.\CNCB0 LINUX_HOST_IP 5000
```

Then use the following AqualinkD setting:

```ini
serial_port=/run/aqualinkd-jandy
device_id=0x60
```

The fixed `0x60` address applies to the PDA panel model. Use an address
appropriate for the selected simulator model when testing a different
protocol.

The com0com project documents the paired-port and TCP arrangement in [Using
com0com and
com2tcp](https://com0com.sourceforge.net/doc/UsingCom0com.pdf), and describes
raw COM-to-TCP bridging in the [com2tcp
README](https://com0com.sourceforge.net/com2tcp/ReadMe.txt).

Raw TCP has no authentication or encryption. Keep it on loopback or an isolated
private network. If the Windows and Linux hosts communicate across an untrusted
network, carry the socket through an authenticated tunnel instead of exposing
port 5000 publicly.

## Startup and validation

Start components in this order so every receiving endpoint exists before the
Jandy simulator begins polling:

1. PTY/TCP bridge, if used.
2. Windows virtual-COM bridge, if used.
3. Jandy panel simulator, with simulated power still off.
4. AqualinkD in the foreground.
5. Switch on the simulated panel so AqualinkD sees its first probe.
6. Validator scenario.

Example foreground AqualinkD invocation:

```bash
sudo aqualinkd -d -vv -c /path/to/generated-aqualinkd.conf
```

Confirm that:

- the Jandy simulator opens the selected COM port;
- AqualinkD remains running and receives serial packets;
- AqualinkD acknowledges the configured device ID;
- `/api/status` and `/api/devices` become available; and
- one simple HTTP action produces the expected serial and status changes.

Run this minimal functional probe before using the setup for programming or
PDA timing tests.

## Validator provenance requirements

Every run should record:

- Jandy simulator package hash and displayed simulator/revision;
- Windows version and whether it is physical or virtual;
- transport type: physical RS485, direct VM PTY, or TCP-backed virtual COM;
- virtual serial, hypervisor, bridge, and adapter versions;
- configured serial settings;
- whether TCP crossed a host, VM-only, or external network;
- monotonic packet and scenario timestamps; and
- observed disconnects, buffering, or reconnects.

Virtual serial transport can change buffering and byte timing. Treat functional
results as valid once the topology is proven, but do not treat timing results as
equivalent to a physical RS485 bus without comparison measurements.
