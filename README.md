🌱 Smart Agriculture System using IoT (ESP32)

This project implements an IoT-based Smart Agriculture (Smart Farming) system that automates irrigation and enables real-time environmental monitoring using sensors, an ESP32 microcontroller, and a cloud platform.

The system improves water efficiency, crop health, and farming productivity by automatically controlling irrigation based on soil moisture levels and providing remote monitoring through a mobile application.

📌 Project Overview

Traditional irrigation methods often lead to water wastage and manual effort.
This project addresses these challenges by using IoT and automation to monitor soil and environmental conditions and trigger irrigation only when required.

Key idea:

“Water crops only when the soil actually needs it.”



🔧 Hardware Components

ESP32 Microcontroller – Central controller with Wi-Fi

Soil Moisture Sensor – Measures soil water content

DHT11 Sensor – Temperature & humidity measurement

5V Relay Module – Controls water pump

Water Pump – Automated irrigation

7.4V Rechargeable Battery – Portable power supply

Breadboard & jumper wires

💻 Software & Tools

Arduino IDE

ESP32 Board Support Package

Blynk IoT Platform

Embedded C / Arduino Framework

⚙️ Working Principle

ESP32 reads:

Soil moisture value

Temperature and humidity (DHT11)

Soil moisture is compared with a predefined threshold

If soil is dry:

Relay turns ON

Water pump starts irrigation

If soil moisture reaches optimal level:

Relay turns OFF

Pump stops

Sensor data is sent to Blynk Cloud

User can monitor and control the system via smartphone

This ensures efficient irrigation and prevents over-watering 

IOT_Group2_Report

.

📱 IoT Features (Blynk)

Live soil moisture display

Temperature & humidity monitoring

Manual pump ON/OFF control

Remote access via smartphone

Real-time status indication (LED)

📊 Key Features

✔ Automated irrigation

✔ Real-time monitoring

✔ Wireless control

✔ Low-cost and scalable

✔ Water conservation

✔ Suitable for remote areas

🧪 Results

Successful automation of irrigation

Reduced water usage

Accurate soil moisture detection

Reliable remote monitoring

Improved farming efficiency and convenience 

IOT_Group2_Report


🚀 Applications

Small & medium-scale farms

Smart gardens

Greenhouses

Precision agriculture

Academic IoT projects

🔮 Future Enhancements

Weather-based irrigation prediction

Solar power integration

Mobile app analytics

ML-based crop water requirement estimation

Multiple field zone support

⚠️ Disclaimer

This project is developed for educational and research purposes.
Electrical components and water pumps must be handled with proper safety precautions.
