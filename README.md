# Self-Balancing Inverted Pendulum Robot

[Leer en español](README_es.md)

A two-wheeled **self-balancing robot (inverted pendulum)** that stabilizes automatically in an upright position from either an upright start or a tilted angle (~40°). It uses a **dual-mode PID controller** driven by angle feedback from an **MPU6050** IMU.

## Hardware Requirements

* **Arduino Nano** (or compatible board)
* **MPU-6050** (gyroscope + accelerometer)
* **TB6612FNG** motor driver
* **2 DC motors** with wheels
* **Li-Po battery** (power supply)
* **Custom soldered PCB and 3D-printed chassis**

## Wiring

### MPU6050 to Arduino
* `VCC` -> `5V`
* `GND` -> `GND`
* `SDA` -> `A4`
* `SCL` -> `A5`

### TB6612FNG to Arduino
* `PWMA` -> `Pin 9`
* `AIN1 / AIN2` -> `Pin 7 / 8`
* `PWMB` -> `Pin 10`
* `BIN1 / BIN2` -> `Pin 5 / 6`
* `STBY` -> `Pin 4`
* `VM / VCC / GND` -> Motor power supply

## PID Mode Switching Logic

```cpp
if (abs(input) > 12) {
  Kp = Kp_fast; Ki = Ki_fast; Kd = Kd_fast;
} else {
  Kp = Kp_slow; Ki = Ki_slow; Kd = Kd_slow;
}
```

## How It Works

### 1. Initialization and Calibration
At startup, the firmware calibrates the MPU6050 sensor and sets the initial orientation as the upright reference.

### 2. Angle Reading
In each `loop()` cycle, the robot reads its tilt angle from the sensor's X-axis to measure the deviation from the upright setpoint (`0°`).

### 3. Automatic PID Gain Scheduling
Two PID gain sets handle different operating regimes:

* **Fast mode (recovery):** Active when tilt exceeds `12°`. Uses more aggressive gains to bring the robot upright quickly from a tilted start.
* **Slow mode (stabilization):** Active near equilibrium (`<= 12°`). Uses softer gains to reduce oscillation and hold balance smoothly.

### 4. PID Output Calculation
The controller computes `output` as the proportional, integral, and derivative combination of the error between the measured angle and the `0°` setpoint.

### 5. Motor Control
Based on the sign and magnitude of the PID output:
* If the robot tilts forward, the motors drive backward.
* If the robot tilts backward, the motors drive forward.
* If the error is very small, the motors stop to avoid jitter.

### 6. Debugging
The current tilt angle and applied motor speed print over Serial so you can monitor system behavior and tune the PID constants.
