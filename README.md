# Arduino-Automatic-Light-control
An Arduino based automatic light cotrol system using an LDR sensor and LED simulated in Tinkercad.
Automatic Light Control System

Project Description

An Arduino-based automatic light control system using an LDR sensor and LED, simulated in Tinkercad.

Components

- Arduino Uno
- LDR sensor
- LED
- 10kΩ resistor
- 220Ω resistor
- Breadboard
- Jumper wires

Working

- The Arduino reads the LDR sensor every 500 ms.
- Low light: LED turns ON.
- High light: LED turns OFF.

Wiring Connections

- LDR: 5V and A0
- 10kΩ resistor: A0 to GND
- LED: D8 through 220Ω resistor
- LED negative terminal: GND

How to Run

1. Open Tinkercad Circuits.
2. Connect the components.
3. Paste the Arduino code.
4. Start the simulation.
5. Adjust the LDR light intensity.

Simulation Screenshot

"Simulation" (simulation.png)

Source Code

See "automatic-light.ino" (automatic-light.ino).

Conclusion

The system automatically controls the LED based on ambient light intensity.
## wiring Diagram
![Wiring Diagram](wiring-digram.png)
