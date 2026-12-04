# Meta Monkey — 4WD Green Line Following Robot

[![CI](https://github.com/harishnarayanaan-prog/VIT---CLASH-OF-COMMITS---META-MONKEY/actions/workflows/ci.yml/badge.svg)](https://github.com/harishnarayanaan-prog/VIT---CLASH-OF-COMMITS---META-MONKEY/actions/workflows/ci.yml)
[![CodeQL](https://github.com/harishnarayanaan-prog/VIT---CLASH-OF-COMMITS---META-MONKEY/actions/workflows/codeql.yml/badge.svg)](https://github.com/harishnarayanaan-prog/VIT---CLASH-OF-COMMITS---META-MONKEY/actions/workflows/codeql.yml)
[![Coverage](https://img.shields.io/badge/coverage-93%25-brightgreen)](CHECKS.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](LICENSE)

> Built for **VIT — Clash of Commits (Major League Hacking / IEEE RAS)**  
> **Interactive Simulator & Video Showcase (Client-Side Simulation — Not Physical Hardware Control):** https://harishnarayanaan-prog.github.io/VIT---CLASH-OF-COMMITS---META-MONKEY/  
> **Cloud Run / Vercel Ready:** `vercel.json` (`outputDirectory: web`) & `Dockerfile` included (see [DEPLOY.md](DEPLOY.md))  
> **Narrated Demo Video (`web/demo.mp4`):** https://harishnarayanaan-prog.github.io/VIT---CLASH-OF-COMMITS---META-MONKEY/demo.mp4

![Full assembled 4WD robot hardware — chassis, Logitech C270 webcam, L298N driver, 3S 18650 battery, Raspberry Pi 4, Arduino Uno, HC-SR04, and green tape](docs/images/assembled-hardware.jpg)

---

## Chosen Vertical

Embedded Autonomous Robotics & Physical Safety Systems — a low-cost **4WD Green Line Following Autonomous Guided Vehicle (AGV)** built on a split-compute Raspberry Pi 4 + Arduino Uno architecture (continuing the existing project vertical framing; no separate challenge vertical statement was supplied).

---

## Approach and Logic

| Problem | How Meta Monkey Solves It |
| ------- | ------------------------- |
| **Bottom IR sensor arrays fail on colored floor tape** and glossy indoor glare, and cannot preview upcoming curves. | Front-mounted **Logitech C270 USB webcam** on a **Raspberry Pi 4** running OpenCV HSV thresholding + **connected-component dual-band tracking** (`near y=170..240` + `far y=90..170`, weights `0.6 / 0.4`) with `v4l2-ctl` manual exposure lock. |
| **Motor brownouts & runaway risk** when high-level Python/Linux stalls or an ultrasonic sensor unplugs. | **Split-compute architecture**: isolated `5 V` Pi rail + `3S 18650` motor rail with common `GND`; **Arduino Uno** enforces a **`500 ms` pulse watchdog**, **fail-safe `-1` ultrasonic timeout**, and **latched emergency stop** requiring explicit `R` reset. |
| **Stray reflections & motor gear shock** during differential turns. | Connected-component largest-blob centroid filtering, explainable `decide()` context layer (`--controller p|pid`, optional `--approach-slowdown`, `--recover-lost`), and **PWM slew-rate limiting** capped at `MAX_PWM = 175` for `6 V` BO motors. |

---

## How It Works

Meta Monkey follows a **Sense → Think → Act** pipeline detailed in [**docs/ARCHITECTURE.md**](docs/ARCHITECTURE.md) and [**docs/ALGORITHMS.md**](docs/ALGORITHMS.md):

1. **Sense**:
   - Logitech C270 webcam captures `320×240` MJPG frames (`pi/robot/main.py`).
   - HC-SR04 ultrasonic sensor polls forward obstacle distance every `60 ms` (`arduino/robot_slave/robot_slave.ino`); Pi computes a median filter (`N=5`, hysteresis `3 cm`) for display/slowdown (`pi/robot/decision.py`).
2. **Think**:
   - `VisionTracker` (`pi/robot/vision.py`) blurs ROI (`y=90..240`), converts BGR → HSV (`GREEN_LO=[35,55,45]`, `GREEN_HI=[95,255,255]`), cleans noise with morphological `OPEN`/`CLOSE`, computes dual-band weighted centroid error `0.6*(near-W/2) + 0.4*(far-W/2)`, and emits a lighting confidence warning (`LOW CONFIDENCE`) when frame brightness or coverage is out of range.
   - Pure `decide(DecisionContext)` (`pi/robot/decision.py`) evaluates safety overrides first (serial disconnect → Arduino fault latch → stale frame `> 0.5 s` → `-1` sensor fault → `< 20 cm` obstacle), then executes `GO` / `RECENTRE` steering with a human-readable `reason` string.
3. **Act**:
   - `Uno` (`pi/robot/serial_link.py`) validates `P`/`PONG` handshakes with retries, buffers complete `\n`-terminated telemetry lines, and sends clamped `M,<left>,<right>,<ms>` pulses (`±175` PWM, `1..500 ms` watchdog) to the Arduino Uno, which drives the L298N H-bridge (`ENA=D5`, `ENB=D6`, `IN1..4=D7..D10`).

---

## Assumptions

- **Track & Floor**: Flat indoor floor with matte high-saturation green tape (`~35 mm` wide) and no large competing green floor objects inside the camera ROI.
- **Lighting**: Moderately consistent indoor illumination (`pi/cam_setup.sh` locks C270 manual exposure); severe glare or darkness triggers a `LOW CONFIDENCE` HUD warning.
- **Network Scope**: The `:8080` MJPEG/JSON diagnostic HUD is intended strictly for **trusted local networks** (binds `127.0.0.1` by default; requires `HUD_TOKEN` / `--hud-token` for non-loopback `--hud-host`).
- **Sensing & Safety**: HC-SR04 ultrasonic protection is **demo-grade**, not a certified safety system; its wide cone misses low/angled obstacles below beam height.
- **Actuation**: No wheel encoders are fitted, so open-loop differential steering provides no odometry; `MAX_PWM = 175` bounds `6 V` BO motor RMS voltage under the `3S 18650` rail.
- **Benchmarks**: Latency numbers reported here were measured on synthetic `320×240` frames on Windows 11 AMD64 (`tests/benchmark.py`), not on the Raspberry Pi 4 unless re-measured via `scripts/bench_pi.sh`.

---

## Security

See [**SECURITY.md**](SECURITY.md) for the full threat model and private vulnerability reporting instructions:
- **HUD (`:8080`)**: Loopback bind (`127.0.0.1`) by default, `GET`/`HEAD` only (`405 Method Not Allowed` otherwise), zero motor-control endpoints, `X-Content-Type-Options: nosniff`, `Cache-Control: no-store`, strict `Content-Security-Policy`, per-IP connection limit (`429`), and timing-safe `HUD_TOKEN` check when exposed on a LAN.
- **Serial & CLI**: Strict camera/serial input validators, line-buffered serial parsing with length/regex bounds and repeated-error safe stop, and Arduino `parseStrictLong` + `ERR,OVERFLOW` guard.
- **Supply Chain**: Exact pinned dependencies in `pi/requirements.txt`, `pip-audit --strict`, `ruff`, CodeQL, and Dependabot.

---

## Testing

- **Python Suite (`tests/test_green_go.py`, `tests/test_web_accessibility.py`)**: `20` automated unit, property-fuzzing (`hypothesis`), golden-master (`tests/fixtures/golden_master.json`), HUD auth/405/headers, serial split-packet/handshake, and HTML/CSS accessibility checks (**93% coverage** across `pi/`).
- **Arduino C++ Firmware (`tests/test_arduino_firmware.cpp`)**: `cppcheck` static analysis + `7` safety-latch scenarios (compiled with `g++` in CI; `arduino-cli` not installed locally so `.ino` runtime logic was kept untouched).
- **Run Locally**:
  ```bash
  python3 -m coverage run --source=pi -m unittest discover -s tests -v
  python3 -m coverage report --fail-under=90
  ruff check pi tests tools
  ruff format --check pi tests tools
  python3 tests/benchmark.py --iterations 500
  pip-audit -r pi/requirements.txt --strict
  ```

---

## Accessibility

The static showcase (`web/index.html`, `web/styles.css`, `web/app.js`) implements:
- Single `h1` with sequential heading hierarchy, semantic `header`/`nav`/`main`/`footer` landmarks, and a keyboard skip-to-content link.
- Native `<button type="button">` controls with visible `:focus-visible` outlines, `min-height: 44px` touch targets, `aria-live="polite"` simulator state/reason updates, and `prefers-reduced-motion` support.
- Light and dark color palettes verified via Python contrast script (`>= 4.5:1` text contrast), `demo.mp4` video with `controls`, `muted`, `preload="metadata"`, non-overlapping `web/captions.vtt`, and an expandable full transcript.
- **Chrome Lighthouse Audit (Live HTTPS GitHub Pages)**: **Accessibility `100/100`**, **Best Practices `100/100`**, **SEO `100/100`**, **Performance `66/100`** (`94/100` on local HTTP, `CLS = 0`).

---

## Hardware Build & Documentation

- [**Complete A-to-Z Hardware Engineering Guide**](docs/HARDWARE_A_TO_Z.md) — BOM, dual-rail power schematic, Arduino `D5..D12` pinout, 4WD parallel motor wiring, and calibration steps.
- [**Algorithms Reference**](docs/ALGORITHMS.md) & [**System Architecture**](docs/ARCHITECTURE.md) — Mathematical pipeline and `Sense -> Think -> Act` diagram.
- [**Innovation, Novelty & Brutally Honest Comparison**](docs/NOVELTY_AND_COMPARISON.md) — Comparison vs. IR arrays, buried wires, and LiDAR ROS bots, plus 6 real-world deployments.
- [**Benchmarks & Verification Methodology**](docs/BENCHMARKS.md) | [**Security Policy**](SECURITY.md) | [**Deployment Guide**](DEPLOY.md) | [**Verification Log**](CHECKS.md) | [**Contributing**](CONTRIBUTING.md)

| Top Deck & Wiring | Front Clearance & Standoffs | Underside Bay | Dual BO Motors |
| :---: | :---: | :---: | :---: |
| ![4WD chassis top view](docs/images/chassis-top.jpg) | ![4WD chassis front view](docs/images/chassis-front.jpg) | ![4WD chassis underside](docs/images/chassis-underside.jpg) | ![Side view of yellow BO motors](docs/images/motors-side.jpg) |

---

## Serial Protocol (`115200` baud, `\n`-terminated)

| Command (Pi → Uno) | Response / Behavior |
| ------------------ | ------------------- |
| `P` | `PONG` |
| `M,<left>,<right>,<ms>` | `OK,M,<l>,<r>,<ms>` (clamps `±175` max PWM, `1..500 ms` watchdog; rejects with `ERR,LATCHED` / `ERR,BAD_*` on invalid/faulted state) |
| `S` | `OK,S` — stops all motors immediately |
| `E` | `OK,ESTOP` — latches emergency stop until `R` |
| `R` | `OK,RESET` (if fresh HC-SR04 ping `>= 20 cm`) or `ERR,RESET_BLOCKED` |
| `D` | `D,<cm>,<STATE>` (`STATE`: `OK`, `FAULT_OBSTACLE`, `FAULT_SENSOR`, `FAULT_ESTOP`) |

---

## Setup & Run Options

### 1. Flash & Test Arduino Uno
1. Flash `arduino/motor_test/motor_test.ino` with wheels elevated to verify forward polarity on all 4 BO motors.
2. Flash `arduino/robot_slave/robot_slave.ino` (`115200` baud).

### 2. Install Dependencies & Configure (`pi/config.json`)
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r pi/requirements.txt
```
Offline HSV calibration suggestion & post-run telemetry analyzer helpers:
```bash
python3 tools/calibrate_hsv.py --tape path/to/tape.jpg --bg path/to/floor.jpg
python3 tools/analyze_run.py logs/run.jsonl
```

### 3. Run Options (`pi/green_go.py`)
```bash
chmod +x pi/cam_setup.sh
./pi/cam_setup.sh
python3 pi/green_go.py --camera /dev/v4l/by-id/<your-webcam>-video-index0
```

| Flag | Default | Description |
| ---- | ------- | ----------- |
| `--hud-host` (`--host`) | `127.0.0.1` | HUD bind host; remote LAN viewing requires `--hud-host 0.0.0.0` + `HUD_TOKEN` |
| `--hud-port` (`--web`) | `8080` | MJPEG/JSON HUD port |
| `--hud-token` / `HUD_TOKEN` | unset | Bearer/query token required when binding non-loopback |
| `--hud-jpeg-quality` | `60` | HUD JPEG compression quality (`10..95`) |
| `--log-level` | `INFO` | `DEBUG`, `INFO`, `WARNING`, or `ERROR` |
| `--controller` | `p` | Steering controller (`p` default, or opt-in `pid` with `--kp`, `--ki`, `--kd`) |
| `--approach-slowdown` | off | Linearly scale speed between `60 cm` and `20 cm` using median-filtered sonar |
| `--curve-slowdown` | off | Proactively trim forward speed when far-band lookahead sees a sharp bend (`|curvature| > 18 px`) |
| `--recover-lost` | off | Turn toward last known error side for `1.5 s` on line loss before stopping |
| `--sonar-window` | `5` | Pi-side ultrasonic median filter window size |
| `--telemetry-log` | unset | Optional safe `.jsonl` path recording per-cycle frames for `tools/analyze_run.py` |
| `--dry-run` | off | Run vision + HUD without opening an Arduino serial port |

---

## Known Limitations

- Single forward HC-SR04 cannot detect low obstacles below its beam or side collisions during pivots.
- Stop-and-pivot `RECENTRE` recovery prioritizes deterministic alignment over high-speed racing smoothness.
- Arduino `robot_slave.ino` blocks all `M` commands (including reverse) while fault-latched until `R` passes a `>= 20 cm` ping.
- `3S 18650` packs charge to `~12.6 V` (above the L298N onboard `5 V` regulator `12 V` limit): verify the L298N `5 V` regulator jumper is removed and the Uno is powered separately via USB, and verify motor terminal voltage after the L298N `~1.4–2.0 V` drop.
- Physical Pi 4 camera FPS, PID hardware tuning, and floor-track runs remain to be measured on hardware (`scripts/bench_pi.sh`).
