# IoT Fire Detection Web Application

This project provides a full-stack real-time IoT Fire Detection System. It consists of three components:
1. **ESP32 Code**: Reads a fire sensor and sends an HTTP POST request upon detecting fire.
2. **Node.js Backend**: Receives the alerts, maintains the device states, and broadcasts them via Socket.IO.
3. **Frontend Dashboard**: A premium, responsive web interface that listens to real-time events and visually/audibly alerts the user.

## Prerequisites

- Node.js installed on your computer.
- Arduino IDE with ESP32 board support installed.

## Step 1: Run the Backend and Frontend

1. Open your terminal and navigate to the backend folder:
   ```bash
   cd backend
   ```
2. The dependencies are already installed. Start the server:
   ```bash
   npm start
   ```
   *You should see "Server running on port 3000"*

3. Find your computer's local IP address (e.g., `192.168.1.100`) using `ipconfig` (Windows) or `ifconfig` (Mac/Linux).
4. Open your browser and go to `http://localhost:3000` or `http://YOUR_LOCAL_IP:3000`. You will see the Fire Monitor Dashboard.

## Step 2: Set up the ESP32

1. Open the `esp32/esp32_fire_sensor/esp32_fire_sensor.ino` file in the Arduino IDE.
2. Update the network credentials:
   ```cpp
   const char* ssid = "YOUR_WIFI_SSID";
   const char* password = "YOUR_WIFI_PASSWORD";
   ```
3. Update the `serverName` with your computer's local IP address:
   ```cpp
   const String serverName = "http://YOUR_LOCAL_IP:3000/alert";
   ```
4. Connect your ESP32 to your computer via USB.
5. Connect your fire sensor's digital output to **GPIO 14** on the ESP32. Ensure the sensor shares a common ground with the ESP32.
6. Select your ESP32 board and port in the Arduino IDE, and click **Upload**.

## Usage

- When the ESP32 connects to WiFi, it will send an initial "safe" state.
- The web dashboard will automatically display `room1` as SAFE.
- If the fire sensor is triggered, the ESP32 sends a "fire" alert.
- The web dashboard will instantly flash red, display FIRE DETECTED, and sound an alarm.
- It will return to SAFE when the fire sensor is no longer triggered.
