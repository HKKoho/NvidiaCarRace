# Architecture

## System overview

```
 Jetson Nano (SBC, "brain")  ──USB-serial──►  C30D board (STM32F407, "muscle")  ──►  4 drive motors
        │                                              │
        │                                              └─► onboard IMU (ICM20948)
        ├──USB-serial──►  YDLIDAR X2 (2D spinning LiDAR, own power bank)
        ├──USB──────────►  Orbbec Astra S (RGB-D camera)
        └──CSI──────────►  Raspberry Pi Camera V2
```

The Jetson is the high-level "brain" (navigation, perception, voice/AI logic — anything that benefits from a full Linux OS and ROS); the C30D is the real-time "muscle" (motor PID, encoders, IMU) — the standard split used across most robots, not specific to this hardware.

## The C30D (motor controller)

- **Board**: WHEELTEC C30D, STM32F407VET6, 4WD, 6-17V input
- **Connects via**: its "serial port 3" (ROS host comms), which has an onboard USB-serial chip (WCH, VID `1a86` PID `55d4`) — appears as a standard CDC-ACM device, not `ttyUSB`
- **Protocol**: confirmed from WHEELTEC's official "STM32 Moving Chassis Development Manual", 115200 baud, 8N1
  - TX (host→MCU), 11 bytes: `0x7B 0x00 0x00 VxH VxL VyH VyL VzH VzL BCC 0x7D` — big-endian int16, Vx/Vy in mm/s, Vz in 0.001 rad/s, BCC = XOR of bytes 0-8
  - RX (MCU→host), 24 bytes @ 20Hz: velocity + accelerometer + gyro + battery voltage, same big-endian/XOR-checksum style
  - **Important**: the firmware has no command-loss timeout of its own — it keeps executing the last velocity it received forever if the link drops. Any driver talking to this board needs its own watchdog (see Safety section).

### Wiring, the hard way

Getting this chassis to actually drive straight and turn correctly took real debugging, worth recording so it isn't re-learned:

- **Kinematics require a left/right pairing, not front/back.** The firmware's 4-wheel kinematics group motor connectors A+B as one lateral side and C+D as the other (`VA=VB=Vx-Vz·k`, `VC=VD=Vx+Vz·k`). Wiring by front/back axle instead of left/right side is an easy mistake and makes turning fail (sides fight each other) while straight-line driving still looks fine.
- **Motor polarity: trust a labeled silkscreen over a multimeter.** The drive motors (JGB37-520 with an encoder breakout board) have their true pinout printed directly on the small encoder PCB: `M+ M- GND VCC B A`. An early multimeter continuity check pointed at the wrong wire pair — a populated encoder board can give deceptively low-resistance readings on non-power pins too. The real motor leads were black (M+) and red (M-).
- **Turn-direction sign convention needed live hardware testing**, not just reading the manual's prose — this chassis's positive Vz turned out to be a *right* turn, opposite an assumption drawn from the manual's gyro-axis description.

## The LiDAR

Identified as a **YDLIDAR X2** core (sold under the OEM name "EAI S4" — read directly off a label on the unit's own mainboard). Protocol confirmed against YDLIDAR's official X2 Development Manual and validated against live captured data.

- 115200 baud, auto-streams continuously once powered (no start command, unlike RPLIDAR's command-based protocol)
- Point-cloud packets: `PH(2B)=0x55AA` `CT(1B)` `LSN(1B)` `FSA(2B)` `LSA(2B)` `CS(2B)` then `LSN`× 2-byte distance samples, all little-endian
- Distance = `Si / 4` in mm; angle interpolated from FSA/LSA
- CS = XOR of all 16-bit words except itself

## The cameras

Two different cameras, two different connection methods:

- **Orbbec Astra S** (USB RGB-D): needs `ros_astra_camera` (OpenNI2 + `libuvc`). On an old Ubuntu 18.04/ROS Melodic Jetson, this needed a few compatibility fixes — an older `libuvc` tag (CMake version mismatch), a `cv_bridge` OpenCV3/4 path symlink, missing OpenCV submodule packages, and one source patch (`uvc_mjpeg2rgb` → `uvc_any2rgb`).
- **Raspberry Pi Camera V2** (native CSI, IMX219): no extra packages, uses the Jetson's own `nvarguscamerasrc`. The gotcha was physical: the Jetson Nano has two CSI slots (CAM0 = I2C bus 7, CAM1 = I2C bus 8) and this camera only worked in CAM1 — confirmed with `i2cdetect`, not by guessing from cable photos. Also needs `videoflip method=rotate-180` to display upright.

A third camera (an unbranded "UC-316" board) was tried and ruled out — its connector physically fit, but `i2cdetect` showed nothing at all on the I2C bus, confirming a genuinely incompatible sensor chip rather than a wiring problem.

## Power

This rig brownout-looped once with wifi + camera + LiDAR all drawing from the Jetson's own USB rail (confirmed via `dmesg`'s `OC ALARM`, timed to the wifi radio's TX power ramp). Fixed by giving the LiDAR its own separate power bank (data-only to the Jetson) — after that, wifi + C30D + LiDAR(data) + camera all ran together stably for 30+ minutes with zero overcurrent alarms.

**A real gotcha for emergency stops**: disconnecting the C30D's main battery is *not* always enough to stop the motors — the USB serial cable itself carries enough 5V backfeed to weakly spin unloaded wheels. Full power-down needs both the battery **and** the USB cable disconnected.

## Safety

- The C30D firmware's lack of a command-loss timeout means any driver needs its own watchdog (auto-send a zero-velocity stop frame if no fresh command arrives within ~0.3s).
- **A same-process software watchdog is not fully reliable on its own.** If the serial port is written to from two different threads (e.g. a command callback and a watchdog timer) without a lock, their writes can interleave and corrupt a frame — the C30D's checksum then silently rejects it and keeps running the last *valid* command, which looks exactly like "the stop didn't work" even though the watchdog's own logic was correct. Fixed with a `threading.Lock()` around every serial write/read.
- Always test with the chassis propped up, wheels off the ground — this is also the vendor's own documented advice, not just caution added here.

## Status

- ✅ Straight-line driving (direction confirmed correct)
- ✅ Turning (sign convention confirmed correct on real hardware)
- ✅ LiDAR obstacle detection (real protocol, validated against live scans)
- ✅ Both cameras (Astra S depth, Pi Camera V2 CSI)
- ⬜ Voice-activated instruction layer (not designed yet — see main README)
