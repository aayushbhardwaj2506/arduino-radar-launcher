# Arduino Radar Launcher System

A small prototype of a radar-guided tranquilizer-dart launcher, built with an Arduino Uno, an ultrasonic sensor and two servo motors. Team project at VIT Chennai, October 2025.

> **Institutional recognition:** This project was selected for exhibition in the institutional project showcase at Vellore Institute of Technology, Chennai, for the NAAC accreditation review.

![Our build: the scanning sensor, the servo launcher and the radar display](images/build.jpg)

## Why

When a zoo animal turns dangerous, keepers sometimes shoot it instead of tranquilizing it, because a missed dart can make things worse. Our idea was to let a sensor find and track the animal so the dart is aimed automatically. This is a classroom prototype with a range of about 5 m (a professional tranquilizer gun reaches 10–15 m). It does not solve the problem, but it shows how sensing and automatic aiming could make non-lethal control easier.

## How it works

| Step | What happens |
|---|---|
| Input | A servo sweeps the HC-SR04 ultrasonic sensor back and forth, measuring distance at each angle. |
| Processing | The Arduino checks each reading and decides whether an object is in range, and at what angle. |
| Output | The sensor servo stops at that angle, the buzzer sounds, and the launcher servo turns to aim. |
| Output | The launcher releases the dart once; a flag stops it firing again at the same target. |

The Arduino also sends each angle and distance over serial to a Processing sketch on a laptop, which draws a live radar screen with detected objects marked.

## Hardware

| Part | Qty | Approx. price (INR) |
|---|---|---|
| Arduino Uno (compatible) | 1 | 325–500 |
| HC-SR04 ultrasonic sensor | 1 | 52–76 |
| SG90 micro servo | 2 | 150–324 |
| 5 V buzzer | 1 | 7–15 |
| Breadboard | 1 | 55–135 |
| Jumper wires | 1 set | 20–90 |
| **Total** | | **609–1,140** |

### Wiring

| From | To |
|---|---|
| HC-SR04 VCC / GND | Breadboard 5 V / GND rails (from Arduino 5V / GND) |
| HC-SR04 Trig | D10 |
| HC-SR04 Echo | D11 |
| Servo 1 signal (sensor sweep) | D12 |
| Servo 2 signal (launcher) | D13 |
| Both servos power / ground | Breadboard 5 V / GND |
| Buzzer + / − | D9 / GND |

Two servos can draw more current than a laptop's USB port supplies, so an external supply on the breadboard rails makes the system run more smoothly.

## Code and circuit diagram

We used the Arduino sketch, the Processing radar display and the circuit design from an open-source project, and built our own hardware around them:

- [ElectroPrash/Radar-Missile-system-using-Arduino](https://github.com/ElectroPrash/Radar-Missile-system-using-Arduino)
  - `Radar.ino`: sensor sweep, detection, buzzer and launcher control
  - `Radar_Gui.pde`: Processing radar display
  - `Circuit_TC.png`: circuit diagram

That code is not copied into this repository; please use it from the original project.

## Team

- Aayush Bhardwaj
- Karthikeyan Saravana
