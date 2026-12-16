# AGENTS.md

## What this is

Umbrella repo for reverse engineering the sensors of a rooted Pixel 7 Pro (Tensor G2, "cheetah"). It holds three things:

1. The sensor inventory and methodology (`README.md`, `HARDWARE.md`).
2. Seven per-sensor repos pinned as git submodules under `sensors/`.
3. The rear spectral sensor (VD6282) work itself: on-device C++ tools that read six raw spectral channels through the vendor `libusf.so`, an Android app and background service for fruit-ripeness measurement, and Python analysis and classifier scripts.

Nothing here runs without the physical phone except the Python scripts in `tools/`, which work on the captures in `data/`.

## Commands

There is no package manifest, Makefile, test suite, linter config or CI. Everything is a script or a single-file program.

| Task | Command | Notes |
| ---- | ------- | ----- |
| Fetch submodules at recorded pointers | `./sync-submodules.sh` | Needs access to each submodule repository. |
| Fast-forward submodules to their tracked branch | `./sync-submodules.sh --remote` | Prints which `sensors/*` pointers moved; committing them is a separate, deliberate step. |
| Build daemon + APK and deploy to the phone | `app/build.sh` | NDK clang++ for `tools/ripeness_daemon.cpp`; `aapt`, `javac -source 1.8 -target 1.8`, `d8`, `zip`, `apksigner` for the app. Always deploys at the end. |
| Deploy, start daemon, launch app | `./launch.sh` (`./launch.sh build` to build first) | Starts `ripeness_daemon -d -p 8765 -o /data/local/tmp/daemon_log.jsonl` as root on the phone. |
| Labeled capture | `tools/capture_fruit.sh <fruit> <stage> [samples]` | Writes `data/fruit/fruit_<fruit>_<stage>_<timestamp>.jsonl`, runs `analyze_fused.py`, retrains when two or more labeled files exist. |
| One-shot spectral capture | `tools/capture_and_analyze.sh [samples] [label]` | Needs a prebuilt `tools/spectral_usf/spectral_reader` (gitignored; compile command in `SESSION3_FINDINGS.md`). |
| Pull recordings from the phone | `tools/pull_data.sh [--clean]` | Into `data/recordings/`. `--clean` deletes the files on the phone. |
| Train / evaluate classifier | `python3 tools/train_ripeness.py <data_dir> [--predict <file>] [--compare]` | Standard library only. Writes `<data_dir>/ripeness_model.json`. |
| Synthetic data + pipeline check | `python3 tools/generate_synthetic.py [--samples N]` or `--validate` | Writes `data/synthetic/` (gitignored). |
| CSV analysis | `python3 tools/analyze_spectral.py <csv>`, `python3 tools/calibrate_spectral.py <raw.csv> [out.csv]`, `python3 tools/ripeness_indices.py <csv>` (or `<dir> --compare`) | Input is `spectral_reader` CSV (columns `wall_time`, `f0`..`f13`). |
| JSONL analysis | `python3 tools/analyze_fused.py <jsonl>` | Input is daemon output. |

The only offline-safe commands are the Python ones. Every shell script except `sync-submodules.sh` talks to the phone.

## Environment the scripts assume

- macOS host with the Android SDK at `~/Library/Android/sdk`: NDK `27.0.12077973` (the `darwin-x86_64` prebuilt toolchain, target `aarch64-linux-android33`), build-tools `35.0.0`, and the newest directory under `platforms/`. `tools/build_sensor_tools.sh` also looks for `d8` there.
- An SSH host alias for the build host with `adb` and the phone attached. Device commands are `ssh <build-host> "adb ..."`; files are staged through `<build-host>:/tmp/` with `scp`. Nothing calls a local `adb`.
- Phone: rooted (`su`), SELinux permissive. Binaries and recordings live in `/data/local/tmp/`.
- No environment variables are read apart from `$HOME`. The TCP port `8765` is hardcoded in `launch.sh`, `RipenessActivity` and `RecordingService`.

## Layout

```
README.md, HARDWARE.md        inventory, methodology, hardware and side-channel notes
HANDOVER.md                   status and quick start for the ripeness system
EXPERIMENTS.yaml              numbered log E001-E018 (id, date, session, name, script, purpose, result, verdict)
SESSION2_FINDINGS.md, SESSION3_FINDINGS.md, SPECTRAL_FINDINGS.md   how raw spectral access was found
APPLICATIONS.md, SENSOR_COMPARISON.md, LITERATURE_REVIEW.md        background notes
launch.sh, sync-submodules.sh
app/
  AndroidManifest.xml         package com.spectral.ripeness, minSdk 24, targetSdk 33
  build.sh
  src/RipenessActivity.java   UI, daemon client, recording, white-reference calibration, torch
  src/RecordingService.java   foreground service that records daemon lines in the background
  res/values/strings.xml
  ripeness.apk                committed debug-signed build
tools/
  ripeness_daemon.cpp         spectral (libusf.so) + VL53L1 ToF -> JSON lines (stdout / -o file / -p TCP)
  spectral_usf/spectral_reader.cpp   standalone spectral reader -> CSV
  *.py                        analysis, calibration, indices, classifier, synthetic data
  *.sh                        capture and deployment helpers
  SensorCapture.java, SensorParse.java, SpectralCapture.java, aoc_spy.c, patch_registry.py   earlier approaches
spectral_reader.c             earlier approach (Android sensor API via dlopen)
cheetah_proto.reg, cheetah_proto_patched.reg   sensor registry pulled from the phone, and a patched copy
data/                         committed captures (CSV, JSONL) and data/fruit/ripeness_model.json
sensors/                      seven submodules (empty until initialized)
```

## How the pieces fit

- `ripeness_daemon` runs as root on the phone. It `dlopen`s `libusf.so`, creates a `UsfSpectralApi`, calls `UsfApiImpl::StartSampling` for sensor type 12 and writes the returned handle into fixed offsets of the object (`0x58`, `0x28`). It also powers the VL53L1 through LWIS, reads the 24-bin histogram over `/dev/i2c-1` and distance from `/dev/input/event3`. The mangled symbol names, object offsets and device paths are tied to this phone's vendor build; treat them as fragile constants and do not "tidy" them.
- Each output line is one JSON object: `seq`, `t`, `aoc_ts`, `gain`, `lux`, `raw`, `frac`, `idx`, `rals`, and `tof` when a histogram was read. The app appends `label`, `als`, `stable`, `pressure` and, in `REC` recordings after `CAL`, `refl`.
- `RipenessActivity` and `RecordingService` are both TCP clients of the daemon on `127.0.0.1:8765`. The daemon keeps a single client at a time.
- `train_ripeness.py` reads `raw`, `idx`, `frac`, `lux`, `refl` and `tof` from labeled lines, keeps only the features common to all samples, and offers nearest-centroid and k-NN classifiers written without third-party packages.

## Conventions the code follows

- Single-file programs with the build command and usage in the header comment. No shared headers or libraries.
- Shell scripts start with `set -e`, mostly resolve the repo root from their own location, and hide device-command stderr with `2>/dev/null`. When a script fails silently, rerun the inner command by hand.
- Python is standard library only, except `tools/analyze_ripeness.py`, which imports `numpy`.
- Channel naming is fixed across C++, Java and Python: `R`, `G`, `B`, `IR`, `CLR1`, `CLR2`; in `spectral_reader` CSVs these are columns `f2`..`f7`, with gain in `f8`.
- Experiments are appended to `EXPERIMENTS.yaml` with the next `E0NN` id and a verdict; data files referenced from an entry are committed under `data/`.
- Submodule pointer bumps are made as their own commits.

## Generated or committed artifacts

- `app/ripeness.apk` is a build output of `app/build.sh` that is tracked. Rebuilding rewrites it; do not commit a rebuilt APK unless that is the task.
- `data/fruit/ripeness_model.json` is rewritten by every `train_ripeness.py data/fruit/` run (and by `capture_fruit.sh` when it auto-trains). The committed copy was trained on the two ambient-light test files, not on fruit.
- `data/spectral_capture_003_calibrated.csv` is `calibrate_spectral.py` output.
- `cheetah_proto_patched.reg` is a patched copy of `cheetah_proto.reg`. The committed patched copy does not match what `tools/patch_registry.py` produces now (the script adds an `addSensor` block; the committed file has `hidden=0` and changed thresholds).
- Gitignored build products: `app/obj/`, `app/dex/`, `app/ripeness-unsigned.apk`, `app/ripeness_daemon`, `app/ripeness.apk.idsig`, `tools/spectral_usf/spectral_reader`, `tools/spectral_usf/libs/`, `data/synthetic/`. `data/recordings/` (written by `pull_data.sh`) is not ignored.

## Data and files to handle with care

This repo is public.

- `tools/calibrate_spectral.py`, `tools/ripeness_daemon.cpp`, `tools/train_ripeness.py`, `tools/generate_synthetic.py`, `EXPERIMENTS.yaml` and `SESSION2_FINDINGS.md` carry one phone's factory calibration values. Do not copy device identifiers or other values read from the phone into new files, logs or commit messages.
- `cheetah_proto.reg` and `cheetah_proto_patched.reg` are vendor configuration pulled from the phone.
- `tools/spectral_usf/libs/` (gitignored) is where vendor libraries pulled from the phone go. Never commit them.
- Never commit anything else pulled from the phone that identifies it or belongs to the vendor (firmware, `/mnt/vendor/persist` contents, fingerprint or TEE data from the submodules), and no photos from `SNAP` or the camera roll.
- `app/build.sh` signs with the standard Android debug keystore and its stock password. Do not replace it with a real signing key in this repo.
- `HARDWARE.md` lists paths on the owner's machines. Do not add more.

## Gotchas found by reading the code

- `launch.sh` and `tools/capture_fruit.sh` deploy `app/ripeness_daemon`, which only exists after `app/build.sh`. Their `scp` errors are silenced.
- `tools/capture_fruit.sh` says it reuses a running daemon, but in that branch it starts a second `ripeness_daemon` process writing to a file rather than reading the TCP stream.
- The daemon's `-n` counts main-loop iterations (50 ms each), not emitted lines, so `-n 50` can yield fewer than 50 samples. `capture_fruit.sh` sleeps `samples / 7 + 5` seconds on that assumption.
- `RipenessActivity` never calls `CameraManager.openCamera`, and `createCameraPreview` has no caller, so `cameraDevice` stays null: the preview is blank and `SNAP` returns early. Only the torch (`setTorchMode("0", ...)`) uses the camera service. The app also never requests the `CAMERA` runtime permission.
- The on-screen ripeness label is `classifyRipeness` in `RipenessActivity` (fixed R/G and NDVI thresholds). The trained model is not used on the phone.
- `RecordingService` (the `BG` path) does not write `refl`; only the activity's `REC` path does.
- `tools/generate_synthetic.py` parses `--noise` but never uses it; per-class noise comes from the `cv` field in `PROFILES`.
- `tools/build_sensor_tools.sh` compiles only `SensorCapture.java`, yet `tools/capture_spectral.sh` falls back to that dex and then runs the class `SpectralCapture`. `SensorCapture`'s event capture is a stub that prints a message. `SESSION2_FINDINGS.md` records the `SpectralCapture` binder route as blocked on the phone.
- `tools/SensorParse.java` declares `public class SensorParse2`, so it does not compile under that file name.
- `tools/quickstart.sh` needs `/tmp/spec_dex/classes.dex` to exist already. `tools/multi_sensor_capture.sh` needs `/data/local/tmp/tof`, `/data/local/tmp/bpf_hist_stream` and `spectral.dex` on the phone; none are built here.
- `tools/unlock_spectral.sh` uses repo-root-relative paths (`tools/patch_registry.py`), so it only works from the repo root, and it prints a `./capture_spectral.sh` hint that is wrong from there. Its `adb pull` and `adb push` run on the build host while the patch step runs locally, with no copy between the two. `EXPERIMENTS.yaml` E001 marks the registry approach a dead end.
- `tools/aoc_spy.c` is a sketch: the probed function name and argument layout are guesses stated in its own comments.
- Older captures (`data/fused_capture_E013.jsonl`, `data/distance_characterization_E015.jsonl`, `data/fruit/test_ambient_*.jsonl`) use an earlier line format (`t`, `acc`, `gain`, `raw`, `idx`, `tof`) and contain saturated ToF histograms, which the analysis scripts filter out with the `photons < 1e8` check.

## Stale or inconsistent docs

- `HANDOVER.md`: says 14 experiments (the log has 18), describes "Record: OFF/ON" buttons (the source has `REC`/`STOP`, `BG`/`BG STOP`, `CAL`, `LIGHT`, `SNAP`), lists `RecordingService.java` twice in its `javac` line, and its manual daemon command differs from what `launch.sh` runs.
- `HARDWARE.md`: its submodule table lists five submodules; `.gitmodules` has seven (two of them are missing from the table).
- The docs disagree on part numbers that no code here can settle: the IMU is LSM6DSR in `README.md`, LSM6DSV in `HANDOVER.md` and `APPLICATIONS.md`, and ICM45631 in `HARDWARE.md`; the barometer is BMP390 in `README.md` and ICP20100 elsewhere; GNSS is BCM47765 in `README.md` and BCM4775 in `HARDWARE.md`; the touch controller differs too. `HARDWARE.md` states it was derived from the kernel source and a live sensor dump. Check on the device before relying on any of them.
- `README.md` status columns for the submodule projects are maintained by hand; the submodule repos are the source of truth.
- `SESSION3_FINDINGS.md` says `tools/patch_registry.py` "needs format correction".

## Do not do without the owner

- Push to `main`, bump submodule pointers, or change `.gitmodules`.
- Run anything that touches the phone: `launch.sh`, `app/build.sh` (it deploys), the capture scripts, `tools/pull_data.sh --clean` (deletes recordings on the phone), and above all `tools/unlock_spectral.sh` (bind-mounts a patched registry over a vendor file and restarts the sensor HAL).
- Change the reverse-engineered constants in `ripeness_daemon.cpp` or `spectral_reader.cpp` (symbol names, offsets, ioctl numbers, device nodes) without a device to test on.
- Publish more device-derived material or research notes. The repo is public.
