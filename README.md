# NvidiaCarRace

AI-driven car race with voice-activating instructions — built on a Jetson Nano SBC and a WHEELTEC C30D (STM32F407) motor controller. Related to [`robot-ai-one-junior`](https://github.com/HKKoho/robot-ai-one-junior): same AI-suggests/code-checks/robot-acts safety discipline, applied to a Jetson car instead of the LEGO/Pi platform.

## Hardware (confirmed working)

| Component | Status |
|---|---|
| **Jetson Nano** (L4T R32.7.1 / JetPack 4.6.1, Ubuntu 18.04) | SBC "brain" — runs ROS Melodic |
| **WHEELTEC C30D** (STM32F407VET6, 4WD motor controller) | Confirmed: straight-line driving (direction fixed) and turning (sign convention fixed) both work correctly on real hardware |
| **YDLIDAR X2** (sold as "EAI S4") | Protocol fully decoded and validated against live data; real obstacle detection working |
| **Orbbec Astra S** (USB RGB-D camera) | Working via `ros_astra_camera` — color + depth streams confirmed |
| **Raspberry Pi Camera Module V2** (native CSI) | Working via `nvarguscamerasrc`, confirmed orientation fix (`rotate-180`) |

See `docs/architecture.md` for the full wiring/protocol writeup and the hard-won lessons from getting here (motor wiring debugging, power-budget brownouts, a serial-port race condition, etc.) — carried over from earlier work on this same hardware.

## What's planned: voice-activated racing

The focus for this repo is layering **voice-activated instructions** on top of the already-working hardware stack:

- Speech → instruction (e.g. "go forward", "turn left", "stop") — likely following the same pattern as the `robot-ai-one-junior` course's voice lessons (Teachable Machine sound classification, or offline speech-to-text via Vosk for numeric commands)
- Instruction → validated motion plan → the existing confirmed-working C30D driver
- LiDAR-based obstacle checking before any forward motion (same safety-first approach as the course's `rai1j` architecture)

This part hasn't been designed in detail yet — see `docs/architecture.md` for what exists today, and treat this README's voice-control section as a placeholder until that design happens.

## Related

- [`HKKoho/robot-ai-one-junior`](https://github.com/HKKoho/robot-ai-one-junior) — the classroom course this hardware bring-up work originated in (lesson 14b: ROS meets C30D, lesson 15b: camera+LiDAR fusion). Much of the groundwork (protocol decoding, driver code, safety lessons) lives there; this repo is where it gets turned into an actual voice-controlled racing car, rather than teaching material.
- [`HKKoho/PiCarSwarm`](https://github.com/HKKoho/PiCarSwarm) — a separate, related project: coordinating a *team* of Pi-based cars (not this Jetson-based one) for competitive racing.
