# pixel-sensor-lab

Reverse engineering the sensors of a rooted Pixel 7 Pro (Tensor G2, codename "cheetah").

Each sensor gets its own project repo with kernel-level tools, raw data extraction, and precision characterization -- all running on-device via `adb shell`. No external hardware, no purchases, software-only.

This repo is the umbrella: it holds the sensor inventory and methodology below, pins the per-sensor repos as git submodules under `sensors/` (see [Sensor repos as submodules](#sensor-repos-as-submodules)), and contains the rear spectral sensor (VD6282) work itself, including a fruit-ripeness measurement daemon and Android app built on it (see [In this repo: rear spectral sensor and fruit-ripeness tools](#in-this-repo-rear-spectral-sensor-and-fruit-ripeness-tools)).

## Hardware platform

| Property   | Detail                                                |
| ---------- | ----------------------------------------------------- |
| Device     | Google Pixel 7 Pro                                    |
| SoC        | Google Tensor G2 (gs201)                              |
| Codename   | cheetah (device), pantah (family)                     |
| OS         | LineageOS, Magisk root, SELinux permissive            |
| Kernel     | 5.10 (android-gs-pantah)                              |
| Sensor hub | AOC (Always-On Computer) -- custom Google coprocessor |
| Interface  | ADB over USB to rooted device                         |

## Sensor inventory

### Completed projects

| Sensor                | Chip           | Kernel module                  | Project                                           | Status                                                                                      |
| --------------------- | -------------- | ------------------------------ | ------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Laser ToF rangefinder | STMicro VL53L1 | `stmvl53l1.ko`                 | [pixel-tof-rangefinder](../pixel-tof-rangefinder) | **Done** -- 2.3um precision, 345Hz, 24-bin photon histograms, 87% CRLB-efficient            |
| Rear spectral sensor  | STMicro VD6282 | AOC sensor hub (`aoc_core.ko`) | _(this repo)_                                     | **Done** -- 6-ch raw spectral (R/G/B/IR/CLR1/CLR2) at 7.8Hz, CV 0.16-0.34%, RALS-calibrated |

### Active projects

| Sensor                | Chip            | Kernel module                       | Project                                                 | Status                                                                                        |
| --------------------- | --------------- | ----------------------------------- | ------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| UWB radio rangefinder | Qorvo DW3000    | `dw3000.ko` + `mcps802154*.ko`      | [pixel-uwb-rangefinder](../pixel-uwb-rangefinder)       | **Session 5** -- DW3000 on spi16.0, all modules built from source, custom kernel building     |
| Dual magnetometer     | MEMSIC MMC56X3X | AOC sensor hub                      | [pixel-mag-gradiometer](../pixel-mag-gradiometer)       | **Session 1** -- 0.061 uT sensitivity via accidental fluxgate effect, metal detector app      |
| Fingerprint camera    | Goodix Delmar   | `goodixfp.ko`                       | [pixel-fingerprint-camera](../pixel-fingerprint-camera) | **Session 4** -- DMA captures during enrollment, TEE feature data extracted, 20+ experiments  |
| EdgeTPU (CPA/matmul)  | DarwiNN v2      | `edgetpu_platform` (`/dev/janeiro`) | [pixel-tpu-cpa](../pixel-tpu-cpa) (canonical repo)      | **E053** -- 53+ experiments, full firmware decompile, 4.29 TOPS INT4 measured, 1.92 TOPS INT8 |

### Candidate sensors (not yet started)

| #   | Sensor                            | Chip (likely)          | Kernel module / access path                    | RE potential                                                                                                                                                                  | Difficulty |
| --- | --------------------------------- | ---------------------- | ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| 1   | **IMU (accel + gyro)**            | LSM6DSR (STMicro)      | AOC sensor hub (`aoc_core.ko`) via IIO / sysfs | High-rate raw inertial data, dead reckoning, seismometry. AOC firmware is a blob but the channel protocol is open.                                                            | Medium     |
| 2   | ~~**Magnetometer**~~              | MMC56X3X (MEMSIC)      | AOC sensor hub                                 | **STARTED** -- see [pixel-mag-gradiometer](../pixel-mag-gradiometer). 0.061 uT fluxgate sensitivity.                                                                          | Medium     |
| 3   | **Barometer**                     | BMP390 (Bosch)         | AOC sensor hub                                 | High-resolution pressure. Floor detection, weather sensing, micro-altitude, door open/close detection. At high rates: breathing, pulse.                                       | Medium     |
| 4   | **Spectral ALS / proximity**      | TMD3719 (AMS/OSRAM)    | AOC sensor hub                                 | 6+ spectral channels + flicker detection. Light source classification, colorimetry, flicker frequency analysis. Hidden capabilities beyond simple lux.                        | High       |
| 5   | **Grip / SAR sensor**             | SX9330 (Semtech)       | AOC sensor hub                                 | Capacitive proximity. Hand detection, grip pattern recognition, body proximity. Normally used for SAR compliance.                                                             | Medium     |
| 6   | ~~**Fingerprint sensor**~~        | Goodix (optical UDFPS) | `goodixfp.ko`                                  | **STARTED** -- see [pixel-fingerprint-camera](../pixel-fingerprint-camera). B/W camera via OLED transillumination.                                                            | Very high  |
| 7   | **GNSS receiver**                 | Broadcom BCM47765      | `bcm47765.ko`                                  | Dual-frequency L1+L5 raw measurements. Carrier phase, raw pseudorange, precision surveying from phone. Android exposes GnssMeasurements API but kernel-level may unlock more. | Medium     |
| 8   | **Haptic driver**                 | Cirrus Logic CS40L26   | `cs40l26-core.ko`                              | Built-in accelerometer for closed-loop feedback. Seismometer, material identification via resonance analysis.                                                                 | Low-medium |
| 9   | **NFC controller**                | ST21NFC                | `st21nfc.ko`                                   | NFC-A/B/F/V, card emulation, reader mode. Raw RF field sensing, passive tag interrogation, metal/material detection.                                                          | Medium     |
| 10  | **Touchscreen digitizer**         | Synaptics              | `syna_touch.ko`                                | Raw capacitance grid. Moisture detection, material proximity sensing, pressure mapping beyond standard touch events.                                                          | Medium     |
| 11  | **Camera sensors (main/UW/tele)** | GN1/IMX386/IMX787      | `lwis.ko` (LWIS framework)                     | Raw Bayer, HDR stacking, astrophotography, computational imaging. Google's LWIS is documented in AOSP.                                                                        | High       |
| 12  | **Temperature sensor**            | On-die (Tensor G2)     | sysfs thermal zones                            | Thermal characterization, die temperature correlation to sensor drift. Limited but useful for calibration.                                                                    | Low        |

### Sensor repos as submodules

The `../<repo>` links in the tables above only resolve when the sensor repos are checked out next to this one. The same repos are pinned here as git submodules (`.gitmodules`, every entry tracking `main`):

| Submodule path               | Repository (from `.gitmodules`)         | Sensor / chip                      |
| ---------------------------- | --------------------------------------- | ---------------------------------- |
| `sensors/tof-rangefinder`    | `essentialols/pixel-tof-rangefinder`    | VL53L1 laser ToF                   |
| `sensors/uwb-rangefinder`    | `essentialols/pixel-uwb-rangefinder`    | DW3000 UWB                         |
| `sensors/mag-gradiometer`    | `essentialols/pixel-mag-gradiometer`    | Dual MMC56X3X magnetometer         |
| `sensors/fingerprint-camera` | `essentialols/pixel-fingerprint-camera` | Goodix optical fingerprint sensor  |
| `sensors/tpu-cpa`            | `essentialols/pixel-tpu-cpa`            | EdgeTPU                            |
| `sensors/amp-eavesdrop`      | `essentialols/amp-eavesdrop`            | CS35L41 speaker amplifiers         |
| `sensors/haptic-microphone`  | `essentialols/haptic-microphone`        | CS40L26A haptic driver             |

`amp-eavesdrop` and `haptic-microphone` have no row in the project tables above; `HARDWARE.md` covers the speaker-amplifier work. A plain clone leaves `sensors/*` empty. Fetching the submodules needs access to each of those repositories:

```bash
./sync-submodules.sh            # init + check out each submodule at the pointer recorded here
./sync-submodules.sh --remote   # fast-forward each submodule to its tracked branch and list moved pointers to commit
```

## Methodology

Each sensor RE project follows the same phased approach, proven on the ToF project (220+ experiments across 9 sessions):

### Phase 1: Reconnaissance

- Identify kernel driver, device nodes, sysfs interfaces
- Map ioctl surface (which commands exist, which are compiled out)
- Read device tree source for I2C address, interrupt lines, power regulators
- Dump initial register map and identify chip revision

### Phase 2: Protocol mapping

- Reverse engineer driver communication protocol (ioctls, I2C, SPI)
- Identify power-on sequence and initialization
- Map register space for raw data access
- Build first working probe tool (read one measurement)

### Phase 3: Raw data extraction

- Bypass HAL/framework to get kernel-direct raw data
- Characterize sample rate, noise floor, resolution
- Build streaming capture tool with CSV output
- Establish baseline measurements for stock vs raw comparison

### Phase 4: Precision characterization

- Allan deviation analysis (noise type identification)
- Budget/timing parameter sweeps
- Thermal drift characterization
- Signal processing optimization (matched filter, MLE, Kalman)

### Phase 5: Applications

- Push beyond intended use (seismometry from ToF, etc.)
- Multi-sensor fusion experiments
- Novel sensing modalities

## Build system

All projects share the same toolchain:

```bash
# Cross-compile for Pixel 7 Pro (aarch64)
CC = aarch64-linux-gnu-gcc  # or aarch64-unknown-linux-musl-gcc
CFLAGS = -static -Wall -Wextra -O2

# Deploy
adb push <binary> /data/local/tmp/
adb shell su -c /data/local/tmp/<binary>
```

The spectral tools in this repo are the exception: `tools/ripeness_daemon.cpp` and `tools/spectral_usf/spectral_reader.cpp` `dlopen` the phone's vendor `libusf.so`, so they are built as dynamic Android binaries with the NDK's clang++ (see [Build and run](#build-and-run) below; `SPECTRAL_FINDINGS.md` records that `dlopen` is a no-op in a static musl binary).

## Experiment tracking

Each project maintains:

| File               | Purpose                                                               |
| ------------------ | --------------------------------------------------------------------- |
| `EXPERIMENTS.yaml` | Numbered experiment log (E001+) with script, purpose, result, verdict |
| `HANDOVER.md`      | Current status, breakthrough metrics, key commands, session history   |
| `FRONTIER.md`      | What's verified, what's dead-end, what's next                         |
| `REQUIREMENTS.md`  | Hard constraints and success criteria                                 |
| `data/`            | Raw CSV captures, named by tool + parameters + duration               |
| `tools/`           | Analysis scripts (Python), helper utilities                           |

This umbrella repo itself has `EXPERIMENTS.yaml` (E001-E018, the spectral sensor work), `HANDOVER.md`, `data/` and `tools/`; it has no `FRONTIER.md` or `REQUIREMENTS.md`.

## In this repo: rear spectral sensor and fruit-ripeness tools

The VD6282 rear spectral sensor sits behind the AOC sensor hub, and Android only exposes a single lux value for it. The code here reads its six raw channels (R, G, B, IR, CLR1, CLR2) by loading the vendor `libusf.so` on the phone and injecting a sampling handle into an unused `UsfSpectralApi` session slot. `SESSION2_FINDINGS.md` and `SESSION3_FINDINGS.md` describe how that was found; `EXPERIMENTS.yaml` logs each step.

Status, per `HANDOVER.md` and the commit history: the measurement and recording system was last changed in May 2026 and is described as feature-complete but awaiting real fruit data. `data/fruit/` holds only two ambient-light test captures and the model trained on them; the classifier pipeline has otherwise been exercised on synthetic data (E018). Later commits only bump submodule pointers and update the inventory.

### Layout

| Path                                     | What it is                                                                                                                                             |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `tools/spectral_usf/spectral_reader.cpp` | Standalone on-device spectral reader (CSV to stdout and `-o` file). Flags: `-n` samples, `-t` seconds, `-s` sensor type, `-o` path.                   |
| `tools/ripeness_daemon.cpp`              | On-device daemon: VD6282 spectral + VL53L1 ToF histogram as JSON lines to stdout, a file (`-o`) and/or a loopback TCP port (`-p`). Also `-n`, `-t`, `-d`. |
| `app/`                                   | Android app `com.spectral.ripeness` (`RipenessActivity`, `RecordingService`), plain `javac`/`d8`/`aapt` build in `app/build.sh`, no Gradle.           |
| `app/ripeness.apk`                       | Committed debug-signed build of the app.                                                                                                               |
| `launch.sh`                              | Deploy daemon + APK, start the daemon on port 8765, launch the app. `./launch.sh build` runs `app/build.sh` first.                                     |
| `tools/capture_fruit.sh`                 | Labeled capture into `data/fruit/`, then analysis and auto-training.                                                                                   |
| `tools/capture_and_analyze.sh`           | One-shot spectral capture, analysis and RALS calibration into `data/`.                                                                                 |
| `tools/pull_data.sh`                     | Pull `*.jsonl` recordings from the phone into `data/recordings/` (`--clean` deletes them from the phone).                                              |
| `tools/analyze_spectral.py`              | Per-channel statistics and Allan deviation for a `spectral_reader` CSV.                                                                                |
| `tools/calibrate_spectral.py`            | Raw counts to RALS-normalized values and a lux estimate.                                                                                               |
| `tools/ripeness_indices.py`              | NDVI, R/G, B/G, NIR/VIS, CLR1/CLR2 and color index from a CSV (or a directory with `--compare`).                                                       |
| `tools/analyze_fused.py`                 | Summary of a daemon JSONL capture (spectral + ToF).                                                                                                    |
| `tools/train_ripeness.py`                | Nearest-centroid and k-NN classifiers over labeled JSONL, pure standard library; `--predict <file>`, `--compare`.                                      |
| `tools/generate_synthetic.py`            | Synthetic labeled JSONL from literature-derived profiles into `data/synthetic/` (gitignored); `--validate` runs the training pipeline on it.           |
| `data/`                                  | Committed captures referenced from `EXPERIMENTS.yaml`, plus `data/fruit/ripeness_model.json` written by `train_ripeness.py`.                           |
| `sync-submodules.sh`                     | Submodule init / fast-forward helper (above).                                                                                                          |
| `HARDWARE.md`                            | Full hardware inventory of the phone and known side-channel research per sensor.                                                                       |
| `APPLICATIONS.md`, `SENSOR_COMPARISON.md`, `LITERATURE_REVIEW.md` | Application ideas, comparison with commercial instruments, fruit-ripeness literature notes.                                   |

Earlier approaches that the findings documents record as dead ends or partial are kept for reference: `spectral_reader.c` (NDK sensor API via `dlopen`), `tools/SensorCapture.java`, `tools/SensorParse.java` and `tools/SpectralCapture.java` (`app_process` + binder), `tools/aoc_spy.c` (BPF kprobe sketch), `tools/patch_registry.py` with `tools/unlock_spectral.sh` and the two `cheetah_proto*.reg` registry files, and the scripts that drive them (`tools/build_sensor_tools.sh`, `tools/capture_spectral.sh`, `tools/quickstart.sh`, `tools/multi_sensor_capture.sh`, `tools/analyze_ripeness.py`).

### Build and run

The scripts are written for one setup and hardcode it:

- a macOS host with the Android SDK under `~/Library/Android/sdk` (NDK `27.0.12077973`, build-tools `35.0.0`, the newest installed platform), `javac`, `zip`, `keytool` and `python3`;
- an SSH host alias `h1` that has `adb` and the phone attached -- every device command goes through `ssh h1 "adb ..."` and files are staged with `scp`;
- the phone rooted with SELinux permissive.

```bash
app/build.sh        # build app/ripeness_daemon (NDK clang++) and app/ripeness.apk, then deploy both
./launch.sh         # deploy, start the daemon (headless, TCP 8765, log to /data/local/tmp/daemon_log.jsonl), launch the app
./launch.sh build   # same, building first

tools/capture_fruit.sh banana green 100          # <fruit> <stage> [samples] -> data/fruit/fruit_<label>_<timestamp>.jsonl
tools/capture_and_analyze.sh 100 indoor_desk_lamp # [samples] [label] -> data/spectral_<label>_<timestamp>.csv (+ _cal.csv)
tools/pull_data.sh                               # recordings from the phone -> data/recordings/

python3 tools/train_ripeness.py data/fruit/ --compare
python3 tools/generate_synthetic.py --validate
python3 tools/analyze_spectral.py data/spectral_capture_003_500samples_60s.csv
```

`tools/spectral_usf/spectral_reader` has no build script; the compile command is in `SESSION3_FINDINGS.md`, and `tools/capture_and_analyze.sh` expects the binary at that path. There are no automated tests and no CI.

The app connects to the daemon on `127.0.0.1:8765`, shows the six channels, NDVI, R/G and NIR/VIS, a threshold-based ripeness label, and writes recordings to `/data/local/tmp/` on the phone: `REC` (foreground), `BG` (foreground service), `CAL` (white-reference calibration; `REC` recordings then carry a `refl` object), `LIGHT` (torch), `SNAP` (camera frame).

Each daemon line is a JSON object with `seq`, `t`, `aoc_ts`, `gain`, `lux`, `raw`, `frac`, `idx`, `rals` and, when the ToF read succeeds, `tof` (`photons`, `dist_mm`, `peak_bin`, `centroid`, `bins`). The app adds `label`, `als`, `stable`, `pressure` and optionally `refl` when recording. The older committed captures (`data/fused_capture_E013.jsonl`, `data/distance_characterization_E015.jsonl`, `data/fruit/test_ambient_*.jsonl`) predate `seq`, `frac` and `rals`.

### Limits and known gaps

- The RALS calibration factors are factory values read from one phone and are hardcoded in `tools/calibrate_spectral.py`, `tools/ripeness_daemon.cpp`, `tools/train_ripeness.py` and `tools/generate_synthetic.py`.
- The in-app ripeness label comes from fixed R/G and NDVI thresholds in `RipenessActivity`, not from the trained model.
- In the current `RipenessActivity` source the camera device is never opened (the preview setup is not called), so the preview and `SNAP` paths are not wired up; the torch toggle is.
- The daemon serves one TCP client at a time, and its `-n` limit counts 50 ms loop iterations rather than emitted lines.
- Several of the earlier-approach scripts depend on things that are not in this repo or do not match each other: `tools/multi_sensor_capture.sh` expects `tof` and `bpf_hist_stream` binaries already on the phone, `tools/quickstart.sh` expects a prebuilt dex in `/tmp/spec_dex/`, `tools/build_sensor_tools.sh` compiles only `SensorCapture.java` while `tools/capture_spectral.sh` runs the `SpectralCapture` class, and `tools/SensorParse.java` declares a class named `SensorParse2`.
- `HANDOVER.md` still lists 14 experiments (the log has 18) and names the app buttons differently from the current source.
- There is no license file.

## AOSP kernel source references

| Resource                     | URL                                                                                                         |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Pixel 7/7 Pro kernel (gs201) | [LineageOS/android_kernel_google_gs201](https://github.com/LineageOS/android_kernel_google_gs201)           |
| Google kernel modules (all)  | [android.googlesource.com/kernel/google-modules](https://android.googlesource.com/kernel/google-modules/)   |
| UWB DW3000 driver            | [google-modules/uwb/qorvo/dw3000](https://android.googlesource.com/kernel/google-modules/uwb/qorvo/dw3000/) |
| AOC (sensor hub) driver      | [google-modules/aoc](https://android.googlesource.com/kernel/google-modules/aoc/)                           |
| LWIS (camera/sensor) driver  | [google-modules/lwis](https://android.googlesource.com/kernel/google-modules/lwis/)                         |
| Device config (pantah)       | [device/google/pantah](https://android.googlesource.com/device/google/pantah/)                              |
| Module prebuilts             | [GrapheneOS/device_google_pantah-kernel](https://github.com/GrapheneOS/device_google_pantah-kernel)         |

## Kernel modules on device (sensor-relevant)

```
stmvl53l1.ko        # VL53L1 ToF laser sensor (reverse engineered)
dw3000.ko            # Qorvo DW3000 UWB transceiver
mcps802154.ko        # IEEE 802.15.4 MAC layer for UWB
mcps802154_region_fira.ko   # FiRa UWB ranging protocol
mcps802154_region_nfcc_coex.ko
mcps802154_region_pctt.ko
aoc_core.ko          # Always-On Computer (sensor hub: IMU, mag, baro, ALS, grip)
aoc_channel_dev.ko   # AOC IPC channels
aoc_char_dev.ko      # AOC character device interface
aoc_control_dev.ko   # AOC control interface
goodixfp.ko          # Goodix fingerprint sensor
bcm47765.ko          # Broadcom GNSS receiver
cs40l26-core.ko      # Cirrus Logic haptic driver (has accelerometer)
cs40l26-i2c.ko
snd-soc-cs40l26.ko
st21nfc.ko           # ST NFC controller
lwis.ko              # Lightweight Imaging Subsystem (camera sensor control)
syna_touch.ko        # Synaptics touchscreen
focal_touch.ko       # Focaltech touch (alternate)
```
