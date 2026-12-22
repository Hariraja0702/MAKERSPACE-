# MAKERSPACE-
An automated classroom
# SMART AUTOMATED CLASSROOM
### An IoT-Based Smart Classroom Automation System Using ESP32

## 1. INTRODUCTION

A Smart Automated Classroom is an IoT-based system designed to control classroom electrical appliances automatically. This project uses an ESP32 microcontroller along with different sensors to automate lights and fans based on classroom conditions. The system reduces electricity consumption, saves time, minimizes manual work, and improves classroom efficiency.

## 2. PROBLEM STATEMENT

In traditional classrooms, lights and fans are operated manually. Sometimes, electrical appliances are left ON even when nobody is present in the classroom. This leads to unnecessary electricity consumption and wastage of energy. Therefore, an automated system is required to control classroom appliances efficiently without continuous human intervention.

## 3. OBJECTIVES

- To automate classroom lights and fans.
- To reduce unnecessary electricity consumption.
- To minimize human intervention.
- To monitor classroom temperature and humidity.
- To detect human presence automatically.
- To develop a cost-effective smart classroom system.

## 4. HARDWARE COMPONENTS

1. ESP32 Microcontroller
2. LDR Sensor
3. DHT11/DHT22 Temperature and Humidity Sensor
4. PIR Motion Sensor
5. Relay Module
6. Light (Bulb)
7. Fan
8. Power Supply
9. Connecting Wires

## 5. WORKING OF COMPONENTS

**ESP32 Microcontroller:** Acts as the main controller and processes information received from the sensors.

**LDR Sensor:** Detects the surrounding light intensity and helps determine whether classroom lighting is required.

**DHT Sensor:** Measures the classroom temperature and humidity.

**PIR Sensor:** Detects human presence inside the classroom.

**Relay Module:** Controls electrical appliances such as lights and fans based on signals from the ESP32.

## 6. WORKING PRINCIPLE

The PIR sensor detects human presence inside the classroom. The LDR sensor measures the surrounding light intensity, while the DHT sensor monitors temperature and humidity.

All the sensor information is sent to the ESP32 microcontroller. The ESP32 processes the collected information according to the programmed conditions and controls the relay module.

When a person enters the classroom, the system can automatically activate the required appliances. The lights operate according to the surrounding light intensity, and the fan can be controlled based on temperature. When the classroom is unoccupied, the system can automatically switch OFF the appliances.

## 7. BLOCK DIAGRAM

The ESP32 microcontroller is connected to the LDR sensor, DHT sensor, and PIR sensor. These sensors provide information to the ESP32. The ESP32 processes the information and sends control signals to the relay module. The relay module controls the classroom lights and fans.

**Block Diagram Flow:**

LDR Sensor + DHT Sensor + PIR Sensor → ESP32 Microcontroller → Relay Module → Light and Fan.

## 8. ADVANTAGES

- Saves electricity.
- Reduces manual work.
- Saves time.
- Provides automatic operation.
- Low-cost implementation.
- Improves classroom efficiency.
- Prevents unnecessary operation of electrical appliances.
- Helps create an energy-efficient learning environment.

## 9. APPLICATIONS

- Schools
- Colleges
- Universities
- Smart Buildings
- Offices
- Conference Rooms
- Educational Institutions

## 10. FUTURE SCOPE

The project can be improved by introducing advanced technologies such as mobile application-based monitoring, Wi-Fi-based remote control, real-time energy monitoring, cloud-based data storage, automatic attendance integration, and voice-controlled appliances. AI-based automation can also be implemented to improve classroom management.

## 11. CONCLUSION

The Smart Automated Classroom using ESP32 provides an efficient and intelligent way to control classroom electrical appliances. By integrating LDR, DHT, and PIR sensors with a relay module, the system helps reduce electricity consumption, save time, and minimize manual intervention.

This project provides a foundation for developing intelligent, automated, and energy-efficient classrooms.

## THANK YOU

**SMART AUTOMATED CLASSROOM**

