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

A physical RS485 electrical layer is probably not required when both endpoints
are software. The Jandy application needs a Windows COM port and AqualinkD
needs a Linux TTY; a raw bidirectional byte stream can join them. This remains
an integration assumption until it has been exercised against every Jandy
simulator included in the package.

Use raw transport. Do not use Telnet mode: Telnet negotiation and escaping can
alter binary RS485 packet bytes.

### Recommended: Windows VM on the Linux AqualinkD host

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
device_id=0xFF
```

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
3. Jandy panel simulator.
4. AqualinkD in the foreground.
5. Validator scenario.

Example foreground AqualinkD invocation:

```bash
sudo aqualinkd -d -vv -c /path/to/generated-aqualinkd.conf
```

Confirm that:

- the Jandy simulator opens the selected COM port;
- AqualinkD remains running and receives serial packets;
- AqualinkD discovers usable device IDs;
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
