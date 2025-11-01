# Face Tracking with Motor

This project demonstrates a simple face-tracking setup using a PC (running a Python script) together with an Arduino-driven stepper motor (28BYJ-48 + ULN2003). The Python side detects a face and sends angle commands over serial to the Arduino. The Arduino sketch (`face_tracking/face_tracking.ino`) converts received angles to stepper steps and moves the motor.

## Repository structure

- `face_tracking.py` — Python controller (face detection + serial commands)
- `requirements.txt` — Python dependencies (use to install OpenCV, pyserial, etc.)
- `face_tracking/face_tracking.ino` — Arduino sketch for controlling 28BYJ-48 stepper via pins 8–11

## Hardware

- Arduino (Uno, Nano, etc.)
- 28BYJ-48 stepper motor
- ULN2003 stepper driver board (commonly bundled with the motor)
- USB A/B or USB micro cable (to connect Arduino to PC)
- Optional: external 5V supply for the stepper (recommended for stable torque)
- Camera (webcam) attached to the PC for face detection

Important power note: the 28BYJ-48 can draw noticeable current. For reliable operation, power the motor from a stable 5V source (not the Arduino 5V pin) and share a common ground with the Arduino. If you power it from the Arduino, avoid long or thin wires and confirm the Arduino regulator can supply the current.

## Wiring

- ULN2003 IN1 -> Arduino digital pin 8
- ULN2003 IN2 -> Arduino digital pin 9
- ULN2003 IN3 -> Arduino digital pin 10
- ULN2003 IN4 -> Arduino digital pin 11
- ULN2003 VCC -> 5V (external 5V recommended)
- ULN2003 GND -> Arduino GND (common ground required)

Double-check the connector orientation on the ULN2003 module; the 4-pin input side should match the IN1..IN4 order above.

## Arduino sketch behavior (`face_tracking/face_tracking.ino`)

- Uses a half-step sequence for the 28BYJ-48 (8-step pattern).
- Constants in the sketch:
  - `STEPS_PER_REV = 4096` (half-step full rotation for 28BYJ-48)
  - `DEG_PER_STEP = 360.0 / STEPS_PER_REV`
  - `current_steps = 2048` (sketch sets initial position to the mid-angle ~90°)
- Angle limits: the `moveToAngle(int target_angle)` function enforces target_angle in [30, 150] degrees — any outside this range are ignored by the sketch.
- Serial settings: `Serial.begin(9600)` — the sketch listens on 9600 baud and expects ASCII integer angles followed by newline.

If you need to change the allowed angle range or start position, edit `face_tracking/face_tracking.ino` accordingly.

## Serial protocol

- Baud: 9600
- Command: ASCII integer representing the desired angle in degrees followed by newline (e.g. `90\n`).
- Valid angles accepted by the sketch: between 30 and 150 (inclusive). Sending other values will be ignored.
- Arduino responds with a plain-text acknowledgement after a move, for example: `Moved to 90 degrees` (the sketch prints this after moving).

Example using `screen` or `minicom` (one-off manual test):

```bash
# send 120 degrees over serial (replace /dev/ttyUSB0 with your port)
printf "120\n" > /dev/ttyUSB0
```

Or using Python (small example):

```python
import serial

ser = serial.Serial('/dev/ttyUSB0', 9600, timeout=1)
ser.write(b'120\n')
print(ser.readline().decode().strip())
ser.close()
```

## Software (PC) — Python side

1. Create and activate a virtual environment (recommended):

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Install dependencies from `requirements.txt`:

```bash
pip install -r requirements.txt
```

3. Connect the Arduino to your PC via USB. Confirm the serial device path (e.g. `/dev/ttyUSB0` or `/dev/ttyACM0` on Linux).

4. Run the face tracking script (if `face_tracking.py` is present and wired to send/receive angles):

```bash
python3 face_tracking.py
```

Note: modify `face_tracking.py` if needed to point to your serial device and adjust detection parameters.

## Calibration & tuning

- Motor smoothness: the Arduino sketch uses `delayMicroseconds(2000)` between step updates. If the motor is jittery, try increasing this (e.g., 2500–3000). If it is too slow, reduce it (1000–1500). Don't go too low or the motor may stall.
- Angle mapping: the sketch maps angles to step counts using `DEG_PER_STEP`. If the physical zero or range is off, adjust either `current_steps` initial value or apply an offset in `moveToAngle`.
- End stops: this simple sketch has no limit-switch detection. Avoid commanding angles outside the physical safe range for your motor mount.

## Troubleshooting

- No serial output / nothing happens:
  - Verify the Arduino is powered and the sketch is uploaded.
  - Confirm the correct serial port and that no other app is using it.
  - Check Serial Monitor at 9600 baud to see the "Stepper ready!" message.

- Motor stalls or skips steps:
  - Increase step delay (longer `delayMicroseconds`) for more torque at the cost of speed.
  - Use an external 5V supply capable of supplying motor current; check wiring.
  - Reduce acceleration (move fewer steps per loop iteration) or add tiny pauses between larger motions.

- Motor vibrates but doesn't move:
  - Check wiring to ULN2003, make sure IN1..IN4 are connected to the pins defined in the sketch (8–11).
  - Try powering the motor from a stronger 5V source.

## Extending the project

- Add limit switches and modify the sketch to perform homing on startup.
- Implement acceleration profiles (ramp up/down) to reduce missed steps.
- Add smoothing/filtering on the Python detection side so the motor doesn't jitter while tracking small face movement fluctuations.
- Replace stepper with a higher torque motor and appropriate driver if you need more torque.

## Quick checklist — before running

1. Upload `face_tracking/face_tracking.ino` to your Arduino.
2. Connect ULN2003 IN1..IN4 to Arduino pins 8..11 and share ground.
3. Power the motor (external 5V recommended).
4. Install Python deps from `requirements.txt` and run `face_tracking.py`.

## License

This repository does not include a license file by default. If you want to open-source it, consider adding an `LICENSE` (for example MIT) and document any attributions.

## Contact / Credits

Created as a simple educational skeleton for facial tracking + motor control. Use responsibly and test carefully with safe power setups.
