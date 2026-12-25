🌱 Smart Agro Farm (ESP32 + FreeRTOS + Firebase)

Link:https://smartagrof.netlify.app/
<img width="1084" height="938" alt="Smart_Agro_Farm_OLED_pages" src="https://github.com/user-attachments/assets/c333d828-d2eb-4050-b81a-3de058e4780a" />

<img width="1877" height="885" alt="Screenshot 2026-12-26 004903" src="https://github.com/user-attachments/assets/19044c59-10e8-4045-8108-7745f3ee3cec" />
<img width="1152" height="864" alt="Gemini_Generated_Image_4fc749c378291c7e" src="https://github.com/user-attachments/assets/6aef3b10-349c-4df6-bfa7-dd13dcf9d28f" />



An IoT-based Smart Agro Farm monitoring and automation system built on the ESP32 DevKit V1 using FreeRTOS, an animated 0.96" SSD1306 OLED display, Firebase Realtime Database, and a responsive 3D web dashboard (index.html).

Monitor and automate plant irrigation, aquaculture fish tanks, and poultry farm air quality in real time from anywhere.

✨ Features

FreeRTOS Multi-Tasking: Dedicated tasks for sensor reading/relay control, smooth OLED UI animations, buzzer alerts, and Wi-Fi/Firebase cloud sync.

Animated 0.96" OLED Interface (4 Pages):

Plant Bed: Soil moisture %, dry/normal/wet status, animated pot fill & drooping/healthy plant, and water droplets when the pump is running.

Fish Tank: Dynamic water level surface with animated waves, 3 swimming fish, rising bubbles, and water temperature.

Poultry House: Coop icon, walking and pecking chickens, spinning exhaust fan animation, air temp, humidity, and MQ-135 gas reading.

System Status: Full telemetry overview, relay states, AUTO/MANUAL mode, and cloud sync status.

Dual-Mode Automation & Live Thresholds:

Switch between AUTO and MANUAL modes directly from the web dashboard.

Adjust Pump Mode (Water Level vs. Soil Moisture), Water ON/OFF %, Soil ON/OFF %, Fan ON/OFF °C, and MQ-135 Gas Alert/Safe thresholds live via Firebase.

Web Dashboard (index.html):

Interactive 3D farm, plant, fish tank, and poultry coop scenes (Three.js).

Real-time telemetry gauges and live graphs (Chart.js).

Web Audio API farm sound effects & unmutable gas/temperature alarm.

Full browser data logging and one-click CSV export.

🛠️ Hardware & Pinout (ESP32 DevKit V1)

Component

ESP32 Pin

Notes

SSD1306 OLED (SDA / SCL)

GPIO 21 / GPIO 22

I2C Address 0x3C (3.3V)

Capacitive Soil Moisture v2 (AOUT)

GPIO 34

ADC1 (Input only, power from 3.3V)

Water Level Sensor (AOUT)

GPIO 36 (VP)

ADC1 (Input only, Wi-Fi safe, 3.3V)

DS18B20 Water Temp (DATA)

GPIO 4

1-Wire with 4.7kΩ pull-up resistor to 3.3V

DHT11 Air Temp/Humidity (DATA)

GPIO 18

Poultry ambient monitoring

MQ-135 Gas Sensor (AOUT)

GPIO 35

ADC1 (Use voltage divider: 10kΩ series, 20kΩ to GND)

Relay 1 (Water Pump)

GPIO 25

Active-HIGH (configurable in code.ino)

Relay 2 (Poultry Fan)

GPIO 33

Active-HIGH (configurable in code.ino)

Active Buzzer

GPIO 26

Fast beep = Gas alert, Slow beep = High temp

📦 Software & Libraries

Install the following libraries via Arduino IDE Library Manager:

Adafruit SSD1306

Adafruit GFX Library

DHT sensor library

Adafruit Unified Sensor

OneWire

DallasTemperature

🚀 Setup & Installation

1. Firebase Realtime Database

Create a project in the Firebase Console and enable Realtime Database.

Set your database rules (for initial testing):

{
  "rules": {
    ".read": true,
    ".write": true
  }
}


(For production, add Firebase Authentication and update rules accordingly.)

2. Flash the ESP32 (code/code.ino)

Open code/code.ino in Arduino IDE.

Update your Wi-Fi credentials and Firebase URL:

const char* WIFI_SSID = "AI";
const char* WIFI_PASS = "Sky12345";
const String FB_URL = "https://YOUR-PROJECT-default-rtdb.firebaseio.com/smartAgroFarm";


Ensure #define WATER_PIN 36 is set for the water level sensor.

Select DOIT ESP32 DEVKIT V1, choose your COM port, and click Upload.

3. Open the Web Dashboard (index.html)

Open index.html and verify const FB matches your Firebase RTDB URL.

Update the TEAM array with your team members' names, roles, and emails.

Open index.html in any modern browser (or host it on GitHub Pages / Firebase Hosting).

📂 Repository Structure

Smart-Agro-Farm/
├── code/
│   └── code.ino      # ESP32 FreeRTOS firmware
├── index.html        # 3D Web dashboard, live graphs, controls & CSV export
└── README.md         # Project documentation


<img width="1877" height="885" alt="Screenshot 2026-12-26 004903" src="https://github.com/user-attachments/assets/f51745ec-5e64-4a4b-b25f-618bad0e768e" />
<img width="1212" height="772" alt="Screenshot 2026-12-26 005523" src="https://github.com/user-attachments/assets/1690e272-06e3-4e2f-8c5b-4dfddeeb09e3" />
<img width="1886" height="942" alt="Screenshot 2026-12-26 005055" src="https://github.com/user-attachments/assets/44596305-1bbf-484b-aa0b-12f6d456a875" />
<img width="1125" height="636" alt="Screenshot 2026-12-26 005028" src="https://github.com/user-attachments/assets/1216f1e5-8532-4a39-ab96-489b79c2afad" />
<img width="1462" height="606" alt="Screenshot 2026-12-26 004947" src="https://github.com/user-attachments/assets/e7756412-ddc2-4b1c-9791-075723253122" />
<img width="1170" height="475" alt="Screenshot 2026-12-26 005749" src="https://github.com/user-attachments/assets/ede66b8f-d958-411b-9933-66758fda5f1f" />
<img width="1176" height="545" alt="Screenshot 2026-12-26 005659" src="https://github.com/user-attachments/assets/420b5d69-311a-4ffe-a71d-2247cc025671" />
<img width="1242" height="821" alt="Screenshot 2026-12-26 005633" src="https://github.com/user-attachments/assets/be24c2c5-8da2-4f39-b5d2-bd5e1cbde7da" />
<img width="1165" height="797" alt="Screenshot 2026-12-26 005602" src="https://github.com/user-attachments/assets/ad4e5e57-f3cc-428a-a86f-599008788dbc" />



🌍 Aligned UN SDGs

SDG 2: Zero Hunger — Healthier crops, fish, and poultry.

SDG 6: Clean Water & Sanitation — Automated pump runs only when needed.

SDG 9: Industry, Innovation & Infrastructure — Low-cost IoT farm automation.

SDG 12: Responsible Consumption — Reduces wasted water and electricity.
