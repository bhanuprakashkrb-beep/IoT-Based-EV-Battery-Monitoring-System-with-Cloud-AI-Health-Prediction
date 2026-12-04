# IoT-Based-EV-Battery-Monitoring-System-with-Cloud-AI-Health-Prediction
An ESP32-based IoT prototype designed to monitor electric vehicle battery parameters and display battery information through local and cloud-connected interfaces.
Project Overview

This project focuses on developing an IoT-based EV battery monitoring system using an ESP32 microcontroller. It monitors battery voltage, current, temperature, and flame-sensor information.

The system displays real-time measurements on a TFT touchscreen, provides battery information through a local HTTP/JSON interface, and uploads selected sensor data to ThingSpeak for remote monitoring through a React-based web dashboard.
Main Features

    ESP32-based sensor acquisition and embedded processing
    Battery voltage and current monitoring
    DS18B20 temperature monitoring
    Flame-sensor input for safety-related monitoring
    ILI9341 TFT touchscreen display
    Embedded HTTP interface with /api/battery JSON endpoint
    ThingSpeak cloud data transmission
    React-based web dashboard
    Firmware-calculated battery indicators and nominal range estimate
    Relay, buzzer, and LED-based safety indications

**Hardware and Technologies**
**Hardware Components**

    ESP32 microcontroller
    Voltage sensor
    ACS712 current sensor
    DS18B20 temperature sensor
    Flame sensor
    ILI9341 TFT touchscreen
    XPT2046 touch controller
    Relay module
    Buzzer
    Indicator LEDs
    EV battery

**Software and Technologies**

    Embedded C / Arduino IDE
    ESP32
    Wi-Fi communication
    HTTP and JSON
    ThingSpeak Cloud
    React.js
    CSS
    MATLAB (for research and analysis)

**System Architecture**

The system follows this process:

    Sensors collect battery parameters.
    ESP32 processes the sensor readings.
    Battery information is displayed on the TFT touchscreen.
    Selected data is uploaded to ThingSpeak.
    A React-based dashboard retrieves cloud data for remote visualization.
    
**Project Images**
1. System Block Diagram

   <img width="676" height="748" alt="Block Diagram" src="https://github.com/user-attachments/assets/61a38962-8055-442e-a1a7-06cfd300e4a4" />
   
3. EV Battery Hardware Implementation
   <img width="1426" height="1103" alt="fig2_hardware_implementation png" src="https://github.com/user-attachments/assets/29988457-d408-42b2-afcb-ecccab58426b" />
   
4. Web Dashboard
   <img width="1878" height="916" alt="dashboard png" src="https://github.com/user-attachments/assets/422073c6-6646-40e4-88af-4b1c2987663d" />

**Published Research Paper**

Title: IoT-Based EV Battery Monitoring System with Cloud AI Health Prediction

Journal: International Journal of Scientific Research in Engineering and Management (IJSREM)

Publication: Volume 10, Issue 11, November 2026

DOI: 10.55041/IJSREM68809

Authors:

    Bhanuprakash K. R.
    Chandan S. G.
    Darshana K. A.
    Mrs. Amrutavarshini S. Hadimani

Affiliation: Department of Electronics and Communication Engineering, Kalpataru Institute of Technology, Tiptur, Karnataka, India.
   
    IJSREM-Research-Paper.pdf
    
**Important Research Note**

The implemented prototype calculates battery percentage, health-related indicators, remaining-life indication, and nominal range using programmed firmware logic.

The paper describes a cloud-based machine-learning framework as a proposed/future extension. It does not claim that a trained and experimentally validated AI model is integrated into the current prototype.

The calculated indicators are prototype estimates and should not be treated as validated battery state-of-health predictions or actual vehicle range.

**Acknowledgement**

Developed as an academic project in the Department of Electronics and Communication Engineering, Kalpataru Institute of Technology, Tiptur, Karnataka, India.
