# sawfish-shd

Notes on `shd`, the Huawei sensor-hub daemon of the Huawei Watch 2
(`sawfish`), gathered to make our own software talk to the watch's sensors,
in particular the GPS receiver behind the hub. Findings and our own
descriptions only: Huawei's binaries and the decompiler output stay out of git
(`blobs/` and `.rea/` are ignored).

The GPS side of the results (the command record, sending UBX to the receiver,
resets) is written up in [asteroid-sawfish-gps](https://github.com/monperrus/asteroid-sawfish-gps), [`docs/shd-protocol.md`](https://github.com/monperrus/asteroid-sawfish-gps/blob/main/docs/shd-protocol.md), with
the tool `tools/shd-ubx.py`.

## Targets

From the watch (AsteroidOS 2.2-nightly, vendor partition of the Android Wear
image), all stripped 32-bit ARM ELF, Android API 25:

| File | sha256 |
|---|---|
| `/system/bin/shd` | `0c4beec5d9e2e6fd456373b28af05152f70a0057edecc7668935ed9df1c6773f` |
| `/system/lib/libsensorhub.so` | `a1a373f8344d7b4de56337d7d57560e3bd7e294a20a94967029c693c4a3ed1f0` |
| `/system/lib/hw/gps.default.so` | `6490462344e75d6cfa9dfde2f9c9c66e1d0b5ffcaa75e0e7778afcb07ed1e513` |
| `/system/lib/hw/flp.default.so` | `caa3a77a40e32946a01bc38c1a5c2c08baa59193943fb1052c75861f65891fd3` |

```sh
for f in /system/bin/shd /system/lib/libsensorhub.so /system/lib/hw/gps.default.so /system/lib/hw/flp.default.so; do
  adb pull $f blobs/; done
```

## Method

[REA](https://github.com/morluto/rea) 6.10.1 (npm `rea-agents`, pinned, run
from the CLI) driving Ghidra 12.2 headless with Temurin JDK 25 (Ghidra 12.2
refuses JDK 21):

```sh
T=/path/to/tools        # Ghidra 12.2, Temurin JDK 25, REA installed with `npm install rea-agents@6.10.1`
export JAVA_HOME=$T/jdk-25.0.5.1+2 PATH=$T/jdk-25.0.5.1+2/bin:$PATH \
       GHIDRA_INSTALL_DIR=$T/ghidra_12.2_PUBLIC REA_ANALYSIS_PROVIDER=ghidra
REA=$T/rea/node_modules/.bin/rea
$REA doctor --json                                  # ghidra: 8/8 checks
$REA analyze blobs/shd --provider ghidra --json > .rea/shd-analyze.json          # 33 s
$REA decompile-all blobs/shd --output .rea/shd-c --provider ghidra --json        # 423 functions, 44 s, 0 failures
```

`decompile-all` wants an output directory that does not exist yet. Then
searching the pseudocode for strings, constants (`0x414`, `0x418`) and
imports (`recv`, `send`) finds the handlers; the live behaviour is checked
on the watch with a logging proxy on shd's sockets ([asteroid-sawfish-gps](https://github.com/monperrus/asteroid-sawfish-gps),
`tools/shd-proxy.py`).

## Findings

Addresses are in shd's load image (base `0x10000`).

- `0x1c3ec`, the per-client reader of `/dev/socket/shdctl`: reads exactly
  1044 bytes, prefixes the client socket, queues the record.
- `0x1c508`, the dispatcher: a switch on the record's command field (offset
  12), after mapping the sensor handle (offset 4) through a 46-entry table at
  `0x2ba90`. Its handlers, by their log names: ProcessSensorActive,
  ProcessSensorDeactive, ProcessSensorSetParameter, ProcessSensorGetParameter,
  ProcessSensorBatch, ProcessSensorFlush, ProcessSensorClibration,
  ProcessSensorGetChipInfo, ProcessSensorGetRegister, ProcessSensorGetStatus,
  ProcessSensorGetPeriod, ProcessSensorGetAlgResult, ProcessSensorStubAlgresult,
  ProcessSensorSetEventSwitch, ProcessSensorSetUserInfo,
  ProcessSensorSetUnitMetricInch, ProcessSensorMCUTest, ProcessSensorUlpm,
  ProcessVirtualSensor, ProcessNonStandardSensor, ProcessMcuVersion,
  ProcessMcuCommuTest, ProcessMcuRawDataConifg, ProcessMcuSetGpioStatus,
  ProcessMcuSetAPDeviceStatus, ProcessGetMcuLogInfo, ProcessGetMcuLogParam,
  ProcessGetMcuLogData, ProcessGetMcuLogDataResult, ProcessGetSingleMcuLogInfo,
  ProcessDateTimeConifg, ProcessGetDateTime, ProcessShdDebug,
  ProcessShdGetDevStatusInfo, ProcessShdPropMcuReboot.
- Command 4 (ProcessSensorSetParameter) copies as many payload bytes as the
  length at offset 144 says. For the GPS handle (`0x25`) the payload is `0x01`
  plus one UBX frame, which goes to the receiver. A record with length 0 is
  acknowledged and does nothing; that was the reason our first records
  "vanished". shd does not check which client sent a record.
- `CreateUbxBuf` (`0x1fde8`) is not the forwarding path: it builds the
  `0xa0`-class notice shd sends clients when FLP (the hub's batched location)
  starts or stops (`0x1fd5c`).

## Hub traffic during a GPS session

shd talks to the hub over SPI (`/dev/spidev0.0`, controller `78b8000.spi`).
The hub signals data with an interrupt (`spidev wake irq`, GPIO 50), which
takes the kernel wakeup source `mcu_commu`: its `active_count` in
`/sys/kernel/debug/wakeup_sources` counts the messages, its `wakeup_count`
the times one woke a suspended watch. The device has no `power/wakeup`
switch: the IRQ's wake is set in the kernel.

shd's log and the HAL's go to Android's `logd`, which runs on AsteroidOS:
`/system/bin/logcat` (root) reads them (`-s shd:D huawei-flp:V`).

Measured 2026-12-01 on the watch:

- GPS off in the hub: no message.
- FLP active (handle `0x2d`): one 512-byte report to `shdflpdata` every
  8 s, four messages each, fix or not; off USB, one wakeup of the
  suspended watch every 7.6 s (341 messages, 122 wakeups in 928 s).
- Each report holds 16 records of 32 bytes: a location and a satellite-view
  record per second. The HAL always asks the hub for period 1000 ms, batch
  15, and drops what its client's period does not need. Asked directly for
  period 60000 ms, batch 255 or other modes, the hub still reports every
  8 s; batch 1 makes it report every second. With `0x2d` deactivated it is
  silent, which the HAL's duty cycle uses for client periods of 60 s and
  more (off for the period minus 20 s).
- Switching the receiver's NMEA, NAV-STATUS and NAV-PVT output off does
  not change the count: the receiver's output is not the source.

Records, commands and numbers: asteroid-sawfish-gps `docs/shd-protocol.md`,
"The hub's batched location", and `tools/shd-flp.py`.

## The fused-location HAL (`flp.default.so`)

From its symbols and strings, and its decompiled code (REA + Ghidra, as for
`shd`; output in `.rea/flp-c`, not in git):

- u-blox's "FusedLocation(GNSS) library", module id `flp`, exporting the
  standard Android fused-location interface: `flp_init`,
  `flp_get_batch_size`, `flp_start_batching`, `flp_update_batching_options`,
  `flp_stop_batching`, `flp_get_batched_location`,
  `flp_flush_batched_locations`, `flp_inject_location`, `flp_get_extension`,
  `flp_cleanup`, behind `flp_device_open` / `flp_get_interface`; a C++ class
  `FLPLocationIf` does the work.
- It accepts GNSS only ("not supporting other resources than GNSS
  provider") and raises periods under 1 s to 1 s.
- It reaches the hub through `CGpsSHD` (`power_on`, `power_off`,
  `setBatch`) and `sensorhub_sensor_setbatch`, i.e. the sensor-hub library's
  batch call, as for the other sensors; `wakealarm_event` suggests it sets
  wake alarms to collect batches.
- `gps.default.so` has the other side of the handover:
  `CUbxGpsState::startFlpProc` / `stopFlpProc`, and logs "nmea log opened &
  flp started, don't stop Original GPS" and "FLP launched, xtran inject ended,
  exec original GPS stop!": the two HALs pass the receiver to each other.

- How it talks to `shd`, as we understand it:

  ```
  read thread (started after init returns):
      if the hub connection is not open: connect shdctl and shdflpdata
      loop: select on shdflpdata (1 s), read up to 1024 bytes,
            if batching: parse the fixes, deliver them, update status
  start_batching(id, options):
      accept only the GNSS source; periods under 1 s become 1 s
      record the request; mode = 3 if "real mode" else 15
      set batch on handle 0x2d with (mode, 1000), then activate handle 0x2d
      start a wake timer only for periods over about 60 s
  ```

- **A race:** the hub connection is opened by the read thread, which runs only
  after `init` returns. A `start_batching` right after `init` sends set-batch
  and activate on a closed connection; both fail, the failure goes only to the
  HAL's log (Android liblog; `/system/bin/logcat` shows it), and `start_batching` still
  returns 0. A capture of `shdctl` then shows only the later flush commands
  (handle `0x2d`, command 11, empty payload), each acknowledged; `shdflpdata`
  carries 32-byte messages starting `0x80`. Waiting 3 s after `init` avoids it.
- With that wait, batching works, also while the application processor
  sleeps (120 fixes in 600 s, every 5 s, the watch suspended 219 s); the fixes'
  timestamps are on the hub's clock, which starts at 2000-01-01 when the hub
  powers up; shd commands `9` (set) and `0x1a` (get) set and read it. Results and the probe are in
[asteroid-sawfish-gps](https://github.com/monperrus/asteroid-sawfish-gps)
(`tools/flp-probe.c`, section "Batched location").

The hub's date/time commands (`ProcessDateTimeConifg` 9,
`ProcessGetDateTime` 0x1a) are described in asteroid-sawfish-gps
`docs/shd-protocol.md`, "The hub's clock", with `tools/shd-time.py`.

Open: the remaining commands' payloads, the `shddata` stream, and the layout
of the fixes on `shdflpdata`.
