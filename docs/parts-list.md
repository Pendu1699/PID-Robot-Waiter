# Parts list (draft)

Prices aren't listed yet. Check current AU suppliers (Core Electronics, Jaycar, Altronics,
AliExpress) and fill in as you buy.

**Phase 1 (drive base) needs:** Drive base, Power & safety, and the ESP32. Arm, mast,
camera and servo buck converter can wait. NFC reader/tags can wait until navigation.

## Compute & sensing

| Qty | Part | Notes |
|---|---|---|
| 1 | Raspberry Pi 4 (8 GB) ✅ owned | High-level control, route planning, ML inference |
| 1 | ESP32 dev board (consider ESP32-S3 DevKitC) | Real-time PID, motors, joints. Base alone needs ~27 GPIO (4× PWM/DIR, 8 encoder pins, 8-ch line sensor, I²C), tight on esp32dev |
| 1 | IMU (BNO085 or MPU-6050) | On end effector. BNO085 has onboard sensor fusion |
| 1 | Pi Camera Module 3 | Plate detection, ArUco markers, obstacle detection |
| 1 | *(optional)* AI accelerator HAT | Faster YOLO inference |

## Drive base

| Qty | Part | Notes |
|---|---|---|
| 4 | Mecanum wheels (~97–100 mm) | 2× left-hand, 2× right-hand rollers. Metal hub, rated ≥ 5 kg per wheel |
| 4 | DC gear motors **with encoders**: JGB37-520, 12 V, ~110 rpm | Encoders needed for wheel speed PID. ~0.55 m/s on 97 mm wheels; ~0.3 N·m needed per wheel, so good margin |
| 4 | Motor brackets + 6 mm couplers/hubs | Check shaft fits the wheel hub |
| 2 | Dual motor drivers: Cytron MDD10A (or 4× DRV8871) | Sized for stall current. TB6612FNG (~1.2 A continuous) is too weak for JGB37-520 |
| 1 | Base chassis plate (aluminium / plywood) | ≥ 400 × 400 mm |
| 1 | IR reflectance sensor array (e.g. QTR-8RC) | Line following, mounted under the front of the base |
| 1 | *(optional)* BNO085 on the base | Heading hold; mecanum wheels slip |
| 1 | NFC/RFID reader (e.g. PN532) | Reads node tags under the base |
| ~20 | NFC sticker tags (NTAG213) | One per junction / table / pickup station |
| — | Black gaffer / painter's tape (removable) | Tape path. Get permission for the venue first |

## Arm

| Qty | Part | Notes |
|---|---|---|
| 3 | NEMA 17 steppers (or NEMA 23 for shoulder) | Base yaw, shoulder, elbow |
| 3 | Stepper drivers (TMC2209) | Quiet, current-limited |
| 3 | Gearboxes, 3D printed planetary / cycloidal | ~20:1 or more, see design notes |
| 2 | High-torque servos (≥ 25 kg·cm, e.g. DS3225) | Wrist pitch & roll |
| 3 | Limit switches | Joint homing |
| 1 | Shoulder counterbalance spring | Halves shoulder torque |
| — | Bearings (608, thin-section for joints), M3/M4/M5 hardware | |

## Structure

| Qty | Part | Notes |
|---|---|---|
| 1 | Aluminium extrusion (2040 / 4040) for mast | ~600–700 mm |
| — | 3D-printed brackets, PETG or ABS | Avoid PLA near motors (heat) |

## Venue / app

| Qty | Part | Notes |
|---|---|---|
| 1 | Wi-Fi router or phone hotspot | eduroam usually blocks device-to-device traffic |
| — | Printed table QR codes + ArUco markers | Table ordering + pickup station pose |
| 1 | Pickup shelf at fixed height | Known position for the arm |

## Power & safety

| Qty | Part | Notes |
|---|---|---|
| 1 | Battery: 12.8 V LiFePO4, 6–10 Ah, built-in BMS | Proposed 12 V system to match the motors. Safer than LiPo; weight helps the low-CoG / ≥ 10 kg target |
| 1 | BMS / battery protection | |
| 1 | Buck converter 5 V ≥ 5 A | For Pi |
| 1 | Buck converter 6–7.4 V | For servos |
| 1 | **Emergency stop button** (latching, cuts motor power) | Required |
| 1 | Main fuse (10–15 A blade) + switch | |
| — | XT60 connectors, 14–16 AWG wire, terminal block / power distribution board | |
