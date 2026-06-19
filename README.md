# Edge-to-Cloud Smart Environmental Monitoring and Safety System

An advanced, IoT-based edge computing system designed for real-time environmental data acquisition, localized hazard mitigation, and cloud telemetry. This project bridges the gap between edge hardware processing and remote cloud platforms, ensuring immediate, life-safety alerting alongside detailed data analytics and a customizable safety threshold configuration interface.

## Why This Project Matters (Real-World Utility)

Industrial environments, smart buildings, and laboratories require constant vigilance against environmental hazards like sudden temperature spikes and toxic gas or smoke accumulation.

Traditional monitoring systems either rely purely on fixed factory thresholds or require complex reprogramming to change safety limits.

This system solves both problems by creating a split architecture:

1. Critical Edge Intelligence: Immediate hazard evaluation and mitigation happen locally at the hardware level with zero dependency on an internet connection.
2. Dynamic Configuration: System administrators can modify safety limits on-site through a secure interface, tailoring the device to the specific environment it is protecting.
3. Cloud Telemetry and Analytics: Long-term data logging, operational trends, and remote tracking are offloaded to the cloud, allowing facility managers to monitor safety states from anywhere in the world.

## System Components and Hardware Selection

The project leverages a robust selection of embedded components, chosen for their reliability, processing architecture, and interface compatibility:

* Core Processor: ARM7 (LPC2148)
Serves as the central edge processing engine. It manages peripheral data routing, handles hardware timers, and coordinates communication protocols.
* Temperature Sensor: LM35
An analog sensor used for precise thermal tracking, providing a linear voltage output proportional to the temperature in Celsius.
* Smoke/Gas Sensor: MQ-2
A high-sensitivity sensor utilized to detect dangerous concentrations of smoke, LPG, butane, and propane gas in the atmosphere.
* Local User Interface: 16x2 LCD Display
Provides an on-site visual readout of current real-time sensor metrics, status updates, and interactive configuration menus.
* Secure Non-Volatile Storage: External I2C EEPROM
Securely retains custom environmental safety thresholds and user-defined configuration pins even during total power loss.
* Primary Output Alarm: Hardware Buzzer
Instantly acts as a physical alert system at the edge when a sensor reads a value beyond safe thresholds.
* Cloud Connectivity: ESP-01 (ESP8266) Wi-Fi Module
Acts as the ultra-compact internet gateway, translating serial data streams from the microcontroller into network payloads for cloud publishing over UART.

## Engineering and System Design

The architecture of this system is carefully engineered to balance immediate, critical safety reactions with continuous cloud syncing and secure user calibration.

### 1. Password-Protected Threshold Configuration

To prevent unauthorized tampering with environmental safety settings, the system includes a local security layer:

* Secure On-Site Modification: Authorized personnel can access a configuration menu to change the active LM35 temperature and MQ-2 smoke limits.
* Persistent Storage: When a new safety threshold is set, the ARM7 writes the updated configuration values directly to the external I2C EEPROM. Because the data is saved in non-volatile memory, the device remembers your custom safety limits even if it is completely powered off and restarted.

### 2. Embedded Control Design and Task Prioritization

To ensure the system never misses a safety event while updating the screen or sending data, the firmware is designed around a strict priority hierarchy:

* Deterministic Preemption: Hazards like smoke detection from the MQ-2 sensor are highly prioritized. If smoke is detected, the processor immediately handles the hazard routing to trigger the buzzer, bypassing lower-priority screen refreshes.
* Peripheral Isolation: The hardware utilizes distinct communication buses. Configuration data and safety pins are fetched over I2C, sensor data is evaluated via analog/digital interfaces, and cloud transmission to the ESP-01 occurs over UART using serial AT commands.

### 3. The Local-to-Cloud Pipeline

The data flows systematically through three distinct stages:

* Edge Processing: The ARM7 reads the LM35 and MQ-2 sensor arrays, checks them against the custom thresholds stored in the external EEPROM, and refreshes the local 16x2 LCD.
* Network Gateway: Data arrays are structured and sent to the ESP-01 Wi-Fi module via serial communication commands.
* Cloud Analytics Dashboard: The ESP-01 module posts the fields to the ThingSpeak IoT Platform, translating raw physical metrics into cloud-hosted visual streams, graphs, and remote data history logs.

## Key Achievements and Core Strengths

* Customizable Safety Control: Engineered a secure, password-protected local interface allowing users to dynamically adjust hazard thresholds without needing to reflash the firmware code.
* Robust Fail-Safe Storage: Outfitted the design with external I2C storage to keep user-defined thresholds and security credentials safe against unexpected power failures.
* Low-Latency Edge Action: Achieved immediate edge alarm triggering via hardware buzzer, ensuring localized hazard mitigation occurs independently of cloud server latency or Wi-Fi disconnection.
