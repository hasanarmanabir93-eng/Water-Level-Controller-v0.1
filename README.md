Water Level Controller v0.1 (ESP32)

Monitor and control your water tank in real-time using an ESP32, an ultrasonic sensor, and a web-based interface.

Features

Real-time water level monitoring.

Displays water level as a percentage and visual tank on the web.

Auto / Manual mode for pump control.

Status messages: Tank Low, Normal, Full.

Mobile-friendly, responsive interface.

OTA (Over-the-Air) updates support.

Easy WiFi setup via WiFiManager.

Hardware Requirements

ESP32 Development Board

Ultrasonic Sensor (HC-SR04 or equivalent)

Relay module for pump control (optional)

Jumper wires

Breadboard

Water tank

Pin Connections
Component	ESP32 Pin
Trig	5
Echo	18
Relay / Pump	Any free GPIO (if using)

Note: Adjust MAX_DISTANCE in the code according to your tank height.

Software Requirements

Arduino IDE (1.8.19 or newer)

Libraries:

WiFiManager

AsyncTCP

ESPAsyncWebServer

AsyncElegantOTA

ESPmDNS

Step 1: Install Arduino Libraries

Open Arduino IDE → Sketch → Include Library → Manage Libraries.

Install these libraries:

WiFiManager

AsyncTCP

ESPAsyncWebServer

AsyncElegantOTA

ESPmDNS

Step 2: Connect the Hardware

Connect the Trig pin of ultrasonic sensor to GPIO 5 of ESP32.

Connect the Echo pin to GPIO 18.

If using a relay for the pump, connect it to any free GPIO pin (e.g., GPIO 23).

Connect VCC and GND properly.

Step 3: Upload the Code

Open Arduino IDE → select ESP32 board.

Copy your Water Level Controller v1 code.

Select the correct port and board type.

Click Upload.

Step 4: Connect to WiFi

ESP32 starts in STA mode and uses WiFiManager.

If ESP32 cannot connect to saved WiFi, it creates an AP with SSID: "Water Level Controller".

Connect to this AP and configure your WiFi through the captive portal.

Step 5: Access Web Interface

Open a browser and go to http://<ESP32_IP> (shown in Serial Monitor).

Web interface shows:

Water level percentage

Tank visual

Auto / Manual mode toggle

Pump ON/OFF toggle

Status messages

Step 6: Pump Control

Auto Mode: System automatically manages pump based on water level.

Manual Mode: Use the ON/OFF toggle to control the pump directly.

Pump state is sent to ESP32 via /control?pump=on or /control?pump=off.

Step 7: OTA Firmware Update

Open browser → http://<ESP32_IP>/update.

Enter OTA credentials:

Username: AElab

Password: 12345

Upload new .bin file to update firmware wirelessly.

Step 8: Serial Monitor

Serial monitor prints:

Water level percentage every 2 seconds

Pump ON/OFF actions

WiFi connection info

Code Notes

readDistance() calculates water level using ultrasonic sensor.

waterLevelPercentage is sent to the web via /data endpoint in JSON.

Web interface uses JavaScript to fetch /data every 2 seconds and update the tank.

OTA handled by AsyncElegantOTA.