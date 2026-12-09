# IoT-Air-Quality-Monitoring-System.

🌍 IoT-Based Air Quality Monitoring System Using ESP8266

An IoT-based Air Quality Monitoring System designed to monitor environmental conditions using an ESP8266 NodeMCU, MQ-135 Gas Sensor and DHT11 Temperature and Humidity Sensor. The system displays real-time sensor readings on a 16×2 LCD and sends the collected data to the Blynk IoT platform for remote monitoring.

📌 Project Overview

Air pollution is a growing environmental concern that affects human health and quality of life. Monitoring air quality is important for understanding environmental conditions and identifying potential pollution.

This project presents a low-cost IoT-based monitoring system that collects environmental data using sensors, processes it through an ESP8266 microcontroller and makes the readings accessible through a Blynk IoT dashboard.

🎯 Objectives

- Monitor environmental conditions using electronic sensors.
- Measure temperature and humidity using the DHT11 sensor.
- Monitor gas sensor response using the MQ-135 sensor.
- Display sensor readings on an LCD.
- Transmit real-time data to the Blynk IoT platform through Wi-Fi.
- Develop an affordable and easily extendable IoT monitoring prototype.

🛠️ Components Required

Component| Purpose
NodeMCU ESP8266| Main microcontroller and Wi-Fi connectivity
MQ-135 Gas Sensor| Gas-sensitive analogue output
DHT11 Sensor| Temperature and humidity measurement
16×2 LCD with I2C| Display sensor readings
Breadboard| Circuit prototyping
Jumper Wires| Electrical connections
USB Cable| Programming and power supply

⚙️ Working Principle

The system operates through the following process:

1. The MQ-135 sensor produces an analogue output in response to the surrounding gas environment.
2. The DHT11 sensor measures ambient temperature and relative humidity.
3. The ESP8266 reads the sensor outputs.
4. The collected readings are displayed on the 16×2 LCD.
5. The ESP8266 connects to a Wi-Fi network.
6. Sensor readings are transmitted to the Blynk IoT cloud platform.
7. Users can remotely monitor the readings through the Blynk mobile or web dashboard.

🔌 Circuit Connections

1. DHT11 Sensor

DHT11 Pin| NodeMCU Pin
VCC| 3.3V
DATA| D4
GND| GND

2. MQ-135 Gas Sensor

MQ-135 Pin| NodeMCU Pin
VCC| VIN / 5V
GND| GND
AO| A0

3. 16×2 I2C LCD

LCD Pin| NodeMCU Pin
VCC| Suitable supply voltage
GND| GND
SDA| D2
SCL| D1

Important electrical note: Check the exact A0 input range of your NodeMCU board before connecting the MQ-135 analogue output. The ESP8266 chip ADC itself supports 0–1V; some NodeMCU boards have an onboard voltage divider. Use appropriate voltage scaling if required. Also ensure that a 5V-powered LCD I2C backpack does not pull SDA/SCL up to 5V; use a suitable logic-level shifter if necessary.

💻 Software and Tools Used

- Arduino IDE – Programming the ESP8266.
- Embedded C/C++ – Microcontroller programming.
- Blynk IoT – Cloud connectivity and remote monitoring.
- Fritzing – Circuit design and visualization.
- ESP8266 Board Package – NodeMCU development support.

📱 Blynk IoT Integration

The Blynk IoT platform is used to display sensor readings remotely.

The following virtual pins are configured:

Virtual Pin| Parameter
V0| Temperature
V1| Humidity
V2| MQ-135 Raw Sensor Reading
V3| DHT11 Sensor Status

The ESP8266 periodically sends sensor readings to the Blynk cloud through a Wi-Fi connection.

🔄 System Architecture

Sensors → ESP8266 NodeMCU → Data Processing → LCD Display + Wi-Fi → Blynk Cloud → Mobile/Web Dashboard

📊 Expected Output

The system provides:

- Real-time temperature readings.
- Real-time relative humidity readings.
- Raw gas sensor analogue readings.
- Local display through the LCD.
- Remote monitoring through the Blynk dashboard.

Note: The MQ-135 reading in this implementation represents raw analogue sensor data. It is not a calibrated gas concentration in ppm or a certified Air Quality Index (AQI).

🚀 Applications

- Indoor environmental monitoring.
- Educational IoT projects.
- Laboratory demonstrations.
- Basic environmental data observation.
- Smart home monitoring prototypes.

🔮 Future Scope

The project can be enhanced by:

- Integrating a dedicated PM2.5 particulate matter sensor.
- Implementing sensor calibration for gas concentration estimation.
- Adding cloud-based data storage and historical analysis.
- Developing notification and alert mechanisms through Blynk.
- Adding multiple monitoring locations.
- Improving accuracy through higher-performance sensors.

⚠️ Limitations

- MQ-135 requires appropriate warm-up and calibration.
- Raw analogue readings cannot directly represent AQI or ppm.
- DHT11 has limited measurement accuracy.
- Results depend on sensor placement, environmental conditions and power supply.
- This prototype is intended for educational monitoring, not safety-critical or certified air-quality measurements.

👩‍💻 Project Information

Project Name: IoT-Based Air Quality Monitoring System

Domain: Internet of Things (IoT) / Embedded Systems

Microcontroller: ESP8266 NodeMCU

Programming Language: Embedded C/C++

Cloud Platform: Blynk IoT

📜 License

This project is licensed under the MIT License. You are free to use, modify and distribute this project with appropriate attribution.

---

⭐ If you find this project useful, consider giving the repository a star!

Developed as an educational project in IoT and Embedded Systems.