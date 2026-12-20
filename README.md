
# 🚦 SafeHalo 2.0
### A Low-Cost Modular Dual-Direction Road-Crossing Awareness System

**Project Category:** Road Safety | Mechanical Design | Embedded Systems  
**Project Type:** Educational Prototype

---

## 📌 1. Project Overview

SafeHalo 2.0 is a low-cost, modular road-crossing awareness prototype designed to demonstrate separate visual warnings for pedestrians and two-wheeler riders.

The system uses sensors connected to an Arduino controller to detect movement and nearby objects in a controlled demonstration area. Based on sensor inputs, it activates separate warning LEDs to communicate **CAUTION** and **WAIT** signals.

The primary objective is to develop an affordable, modular, and easy-to-maintain structure that integrates mechanical design with basic embedded electronics.

## ⚠️ 2. Problem Statement

At road crossings and junctions, pedestrians and two-wheeler riders may not notice each other in time. This lack of awareness can create potentially dangerous situations.

SafeHalo 2.0 explores a simple electronic warning concept that demonstrates how separate visual alerts could improve awareness between the two sides.

## 💡 3. Proposed Solution

SafeHalo 2.0 uses two sensors and an Arduino controller.

| Component | Function |
|---|---|
| PIR Sensor | Detects movement in the pedestrian demonstration area |
| Ultrasonic Sensor | Detects nearby objects in the approach demonstration area |
| Arduino Controller | Processes sensor inputs and controls warning indicators |
| Rider CAUTION LED | Provides a warning on the rider-facing side |
| Pedestrian WAIT LED | Provides a warning on the pedestrian-facing side |

When both sensor conditions are detected, both warning indicators turn ON.

## ⚙️ 4. Working Principle

| Sensor Condition | System Response |
|---|---|
| No movement and no nearby object | Both warning LEDs OFF |
| PIR movement detected | Rider CAUTION LED ON |
| Ultrasonic nearby-object detection | Pedestrian WAIT LED ON |
| Both conditions detected | Both warning LEDs ON |

The Arduino's built-in D13 LED can blink to indicate that the controller program is running.

**Important:** An OFF warning indicator does not mean that the road is safe.

## ✨ 5. Key Features

- Modular mechanical design with detachable sensor holders.
- Dual-direction visual warning indicators.
- Adjustable sensor mounting arrangements.
- Removable electronics enclosure.
- Replaceable sensor modules for easy maintenance.
- Low-cost construction using commonly available components.
- Basic controller status indication through the built-in LED.

## 🔩 6. Hardware Requirements

| Component | Purpose |
|---|---|
| Arduino Uno-compatible board | Main controller |
| PIR HC-SR501 sensor | Movement detection |
| HC-SR04 ultrasonic sensor | Nearby-object detection |
| LEDs | Warning indicators |
| Resistors | LED current limiting |
| Breadboard | Circuit connections |
| Jumper wires | Electrical connections |
| Cardboard / Foam board | Prototype structure |
| USB cable | Power and programming |

## 🔌 7. Pin Configuration

| Component | Arduino Pin |
|---|---|
| PIR Sensor OUT | D2 |
| Ultrasonic TRIG | D3 |
| Ultrasonic ECHO | D4 |
| Rider CAUTION LED | D8 |
| Pedestrian WAIT LED | D9 |
| Built-in Status LED | D13 |

**Note:** External LEDs must use suitable current-limiting resistors. Disconnect USB power before modifying circuit connections.

## 🏗️ 8. Mechanical Design

The prototype consists of five main structural elements:

1. Stable base and support pole.
2. Detachable PIR and ultrasonic sensor holders.
3. Two-sided warning indicator panel.
4. Removable electronics enclosure.
5. Adjustable mounting brackets.

The modular arrangement allows individual components to be accessed, repositioned, and replaced without rebuilding the complete structure.

## 🚀 9. Project Innovation

SafeHalo 2.0 focuses on combining a simple dual-direction warning demonstration with a modular mechanical structure.

Its design contributions include:

- Separate warning outputs for pedestrians and riders.
- Detachable and adjustable sensor mounting.
- Easy-access electronics enclosure.
- Replaceable components for easier maintenance.
- Affordable construction suitable for educational demonstrations.

The project builds upon existing intelligent-crossing concepts and does not claim that sensor-based pedestrian warnings are entirely new.

## 🧪 10. Testing and Validation

The prototype will be evaluated through controlled indoor demonstrations.

### Planned Tests

1. PIR movement detection test.
2. Ultrasonic nearby-object detection test.
3. Rider warning LED activation test.
4. Pedestrian warning LED activation test.
5. Simultaneous warning activation test.
6. Sensor replacement and maintenance test.

Actual observations, successful trials, unexpected activations, and invalid readings will be recorded.

## 🎯 11. Expected Outcomes

The expected outcome is a working tabletop prototype demonstrating:

- Sensor-based input detection.
- Arduino-based control logic.
- Separate visual warning indicators.
- Modular mechanical construction.
- Easy access and replacement of components.
- Practical low-cost educational design.

## ⚙️ 12. Limitations

- PIR detects movement, not pedestrian identity.
- Ultrasonic sensing detects nearby objects, not specifically motorcycles or vehicles.
- The prototype does not calculate vehicle speed or collision probability.
- Sensor readings may be affected by environmental conditions and positioning.
- The system has not been validated for real road conditions.

An inactive warning indicator must never be interpreted as proof that a crossing is safe.

## 🔮 13. Future Improvements

- Explore more advanced sensing technologies.
- Improve sensor-fault detection and fail-safe behavior.
- Develop a stronger weather-resistant enclosure.
- Improve mounting and structural durability.
- Conduct further controlled testing and independent safety evaluation.

## 📝 14. Conclusion

SafeHalo 2.0 is an affordable, modular road-crossing awareness prototype combining mechanical design and embedded electronics.

By integrating movement detection, nearby-object detection, separate warning indicators, and replaceable mechanical modules, the project explores a practical approach to demonstrating dual-direction crossing awareness.

### SafeHalo 2.0 – Affordable. Modular. Dual-Direction.

---

## ⚠️ Safety Disclaimer

SafeHalo 2.0 is an educational proof-of-concept prototype only. It is not a certified traffic-control or collision-avoidance system.

It must not be installed on public roads or used to guide real traffic. All demonstrations and testing must take place in a controlled indoor environment.

---

**Project Focus:** Road Safety | Arduino | Embedded Systems | Mechanical Design | Modular Innovation
## Installation

## 🛠️ 15. Installation & Dependencies

### 1. Software Requirements
- Arduino IDE 2.x
- Arduino AVR Boards package (for Arduino Uno)
- USB-to-Serial driver (if required by your board)
- Windows / Linux / macOS

### 2. Hardware Dependencies
- Arduino Uno-compatible board
- PIR HC-SR501 sensor
- HC-SR04 Ultrasonic sensor
- 2 LEDs (CAUTION and WAIT)
- Current-limiting resistors
- Breadboard and jumper wires
- USB cable
- Cardboard / foam board structure

### 3. Installation

**Step 1:** Download Arduino IDE from:

https://www.arduino.cc/en/software

**Step 2:** Install Arduino IDE and open it.

**Step 3:** Connect the Arduino board to your computer through USB.

**Step 4:** Select:
- Board: Arduino Uno
- Port: Correct COM port

**Step 5:** Open `SafeHalo.ino`.

**Step 6:** Verify and upload the Arduino program.

### 4. Dependencies

No external Arduino libraries are required for the basic program.

The project uses built-in Arduino functions:

| Function | Purpose |
|---|---|
| `pinMode()` | Configure input/output pins |
| `digitalRead()` | Read sensor signals |
| `digitalWrite()` | Control LEDs |
| `pulseIn()` | Measure ultrasonic pulse duration |
| `delay()` | Control timing |
| `Serial.begin()` | Initialize serial communication |

### 5. Run the Project

1. Power the Arduino using USB.
2. Allow the PIR sensor to initialize.
3. Test movement detection.
4. Test ultrasonic object detection.
5. Observe the CAUTION and WAIT LEDs.

### ⚠️ Safety Notice
This is an educational prototype for controlled indoor demonstrations only. It is not certified for real-road traffic control or collision prevention.
    
## Screenshots
"https://github.com/user-attachments/assets/eacf3054-f9eb-4e4a-8949-1bdfef42493a" 

"https://github.com/user-attachments/assets/6f1469d4-da98-44d6-8ad3-7bf29135ff7c" 

## Demo


https://github.com/user-attachments/assets/40fe515f-1976-46f6-82bb-51ba7fa8eea0