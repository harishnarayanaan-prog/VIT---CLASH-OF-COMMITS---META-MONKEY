# Security Policy

## Supported Versions

| Version / Branch | Supported |
| ---------------- | --------- |
| `main`           | Yes       |

## Scope Notes

- **Diagnostic HUD (`:8080`)**: Designed strictly for **trusted local networks**. It binds to `127.0.0.1` by default, exposes zero motor-control endpoints, and requires `HUD_TOKEN` / `--hud-token` when bound to non-loopback addresses.
- **Ultrasonic Safety Stop**: The HC-SR04 `< 20 cm` obstacle stop and `500 ms` watchdog are **demo-grade educational safeguards**, not a certified industrial safety system.

## Threat Model & Mitigations

| Attack Surface | Risk | Mitigation Implemented |
| -------------- | ---- | ---------------------- |
| **Pi Diagnostic HTTP HUD (`:8080`)** | Unauthorized LAN access to camera feed or denial-of-service | Binds to `127.0.0.1` by default; `GET`/`HEAD` only (`405` otherwise); optional `--hud-token` (`HUD_TOKEN`) checked via `hmac.compare_digest`; per-IP concurrent connection cap (`4` max, `429` above limit); `5.0 s` socket timeout; zero motor-control endpoints. |
| **USB Serial Protocol (`115200` baud)** | Malformed commands, split packets, out-of-range PWM, stale commands | Pi enforces line-buffered parsing with regex bounds and repeated-error stop; Arduino `robot_slave.ino` enforces strict `parseStrictLong`, `±175` motor safety cap, `1..500 ms` pulse watchdog, overflow flush (`ERR,OVERFLOW`), and latched fault states (`FAULT_OBSTACLE`, `FAULT_SENSOR`, `FAULT_ESTOP`). |
| **Physical Safety / Sensor Tampering** | Unplugged HC-SR04 failing open | Missing echoes (`pulseIn == 0`) return `-1`; `3` consecutive `-1` readings latch `FAULT_SENSOR` and halt motors until explicit `R` reset passes a healthy ping. |
| **CLI & Config Injection** | Arbitrary device paths or out-of-range ports | `validate_camera_source` and `validate_serial_port` enforce strict device/extension patterns and port bounds. |
| **Supply Chain & Secrets** | Vulnerable packages or committed tokens | Exact pins in `pi/requirements.txt`, weekly Dependabot updates, CodeQL, `pip-audit`, and secret scanning in CI. |

## Reporting a Vulnerability

Please report security issues privately using **GitHub Private Vulnerability Reporting** (`Security` → `Advisories` → `Report a vulnerability`) on `https://github.com/harishnarayanaan-prog/VIT---CLASH-OF-COMMITS---META-MONKEY`. Do not disclose unpatched vulnerabilities in public issues.
