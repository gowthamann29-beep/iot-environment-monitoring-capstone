# iot-environment-monitoring-capstone
Smart Environmental Monitoring System Using IoT

1. Project Overview

This project is a complete IoT-based environmental monitoring system. It monitors temperature, humidity and air quality using simulated sensors and displays the readings on a live web dashboard.

The system uses MQTT communication to transfer sensor data from a virtual IoT device to a dashboard.

Note: This project uses software simulation and does not require physical hardware.

2. Objectives

- Monitor environmental conditions.
- Collect temperature and humidity readings.
- Monitor simulated air quality.
- Transfer data using MQTT protocol.
- Display readings on a web dashboard.
- Store data when the network is unavailable.
- Automatically reconnect when the network returns.

3. Technologies Used

- Python
- MQTT Protocol
- Flask
- HTML
- CSS
- JavaScript
- SQLite
- Docker

4. System Architecture

Virtual IoT Device
↓
MQTT Communication
↓
MQTT Broker (Mosquitto)
↓
Data Processing
↓
Web Dashboard
↓
User Monitoring

5. Components Required

Software Components

1. Python – Programming language.
2. MQTT – Communication protocol.
3. Mosquitto – MQTT broker.
4. Flask – Dashboard backend.
5. HTML and CSS – Dashboard design.
6. SQLite – Offline data storage.
7. Docker – Running the services.

6. Working Principle

1. The virtual IoT device generates temperature, humidity and air-quality readings.
2. The device converts the readings into JSON format.
3. MQTT sends the readings to the broker.
4. The Flask dashboard receives the data.
5. The dashboard displays the latest sensor readings.
6. If the network fails, the device stores readings in an SQLite database.
7. After reconnection, the queued readings are transmitted.

7. Reliability Features

- Automatic MQTT reconnection.
- Offline data buffering.
- Persistent SQLite storage.
- Configurable sensor publishing interval.
- Environment-based configuration.
- No hard-coded credentials in the device source code.

8. Power Management

The simulator uses a configurable publishing interval and sleep operation to avoid unnecessary continuous processing.

In a real hardware implementation, deep sleep and battery monitoring can be used to reduce power consumption.

9. Applications

- Smart homes.
- Environmental monitoring.
- Indoor air-quality monitoring.
- Industrial monitoring.
- Smart agriculture.
- Educational IoT demonstrations.

10. Advantages

- Low-cost software simulation.
- No physical hardware required.
- Real-time dashboard updates.
- Reliable communication.
- Offline data storage.
- Easy to extend with actual sensors.

11. Future Scope

- Integration with ESP32 or Arduino.
- Real temperature and humidity sensors.
- Cloud-based data storage.
- Mobile application development.
- Historical data visualization.
- Email and notification alerts.

12. Conclusion

The Smart Environmental Monitoring System demonstrates a complete IoT communication chain from a virtual device to a user-friendly dashboard. It uses MQTT for communication, SQLite for offline buffering and Flask for data visualization.

This project provides practical knowledge of IoT architecture, network communication, data processing and reliability.

Project Type

IoT Capstone Project – Software Simulation

Repository Name

iot-environment-monitoring-capstone

Developed as an internship capstone project.