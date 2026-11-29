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

## The fused-location HAL (`flp.default.so`)

From its dynamic symbols and strings (no decompilation yet):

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

Whether the hub really collects fixes while the application processor
sleeps is the question; a probe that drives this HAL through libhybris is in
[asteroid-sawfish-gps](https://github.com/monperrus/asteroid-sawfish-gps)
(`tools/flp-probe.c`, section "Batched location").

Open: the remaining commands' payloads, the `shddata` and `shdflpdata`
streams (the latter is what `flp.default.so` presumably reads), and whether
FLP batching works while the application processor sleeps.
