# Mini-ridar-system-by-using-esp32-and-servo-motors
A mini radar system uses an ESP32, a servo motor, and an ultrasonic sensor to detect objects. The servo rotates the sensor to scan the area, while the ultrasonic sensor measures distance using echo signals. The ESP32 processes and displays the data, creating a radar-like scanning effect...
:

📡 Mini Radar System – Circuit Description

The Mini Radar System circuit is based on the ESP32, an ultrasonic sensor (HC-SR04), and a servo motor. The ESP32 acts as the main control unit, which rotates the servo motor and receives distance data from the ultrasonic sensor.

🔧 Component Connections

1️⃣ ESP32 (Controller)

The ESP32 is the central controller of the system. It:

Generates PWM signals for the servo motor

Sends trigger signals and receives echo signals from the ultrasonic sensor

Sends distance data to the serial monitor or ThingSpeak

2️⃣ Ultrasonic Sensor (HC-SR04)

The ultrasonic sensor has four pins:

VCC → ESP32 5V

GND → ESP32 GND

TRIG → ESP32 digital output pin

ECHO → ESP32 digital input pin

Working: The ESP32 sends a trigger pulse to the sensor. The sensor emits ultrasonic waves that reflect back from an object. The ESP32 measures the echo time and calculates the distance.

3️⃣ Servo Motor

The servo motor has three wires:

Red (VCC) → External 5–6V supply

Brown/Black (GND) → ESP32 GND

Yellow/Orange (Signal) → ESP32 PWM pin

Working: The ESP32 sends PWM signals to rotate the servo from 0° to 180°, allowing the ultrasonic sensor to scan left and right.

🔄 Overall Circuit Working

ESP32 changes the servo angle step by step

Ultrasonic sensor scans the area

Distance is measured at each angle

ESP32 processes angle and distance data

Output is displayed on serial monitor, radar display, or ThingSpeak

⚠ Important Points

Common ground is required for all components

External power supply is recommended for the servo motor

ESP32 3.3V PWM signal is suitable for servo control
