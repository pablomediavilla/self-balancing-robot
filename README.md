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
