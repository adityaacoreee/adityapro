# IoT Fire Detection Web Application

We will build a full-stack real-time IoT application. The system will consist of an ESP32 microcontroller acting as the client to detect fires, a Node.js backend to receive the alerts and broadcast them, and a web dashboard to display the alerts in real-time.

## User Review Required

Please review the proposed structure. I will create all files inside your `d:\anti` workspace.
- The backend will use `express`, `cors`, and `socket.io`.
- The frontend will be a static web app served by the backend or opened directly, using vanilla HTML/CSS/JS and `socket.io-client`.
- The ESP32 code will use standard `WiFi.h` and `HTTPClient.h`.

Are there any specific preferences for the design of the frontend, or is a sleek dark-mode modern UI acceptable? Do you want me to implement the optional login page for the frontend?

## Proposed Changes

### Backend

We will initialize a Node.js project and set up a server to handle incoming HTTP requests from the ESP32 and websocket connections from the frontend.

#### [NEW] [package.json](file:///d:/anti/backend/package.json)
Initialize Node dependencies: `express`, `socket.io`, `cors`.

#### [NEW] [server.js](file:///d:/anti/backend/server.js)
Sets up an Express server with an endpoint `POST /alert` to receive data (`{ status, deviceId }`) from the ESP32. It stores the latest device states in memory and uses Socket.IO to broadcast changes to all connected web clients.

### Frontend

A modern, responsive, dark-themed dashboard to show the real-time status of connected devices.

#### [NEW] [index.html](file:///d:/anti/frontend/index.html)
The main dashboard UI. Displays "SAFE" or "FIRE DETECTED" status along with the last updated timestamp. Will include an audio element for the alarm sound.

#### [NEW] [style.css](file:///d:/anti/frontend/style.css)
CSS for a premium UI look, using dark mode and dynamic animations (e.g., pulsing red when fire is detected).

#### [NEW] [app.js](file:///d:/anti/frontend/app.js)
Connects to the backend via Socket.IO, listens for updates, and updates the DOM dynamically. Also handles playing the alert sound and showing popups.

### ESP32

Arduino C++ code for the ESP32 microcontroller.

#### [NEW] [esp32_fire_sensor.ino](file:///d:/anti/esp32/esp32_fire_sensor/esp32_fire_sensor.ino)
Connects to a specified WiFi network. Continuously reads the digital input from the fire sensor. When triggered, it sends an HTTP POST request with a JSON payload to the backend server.

### Documentation

#### [NEW] [README.md](file:///d:/anti/README.md)
Step-by-step instructions on how to set up the ESP32, run the backend server, and open the frontend dashboard.

## Verification Plan

### Manual Verification
1. I will start the Node.js backend using the `run_command` tool to ensure it starts without errors.
2. I will provide a curl command to mock the ESP32 sending a POST request to verify the backend handles it correctly.
3. You can review the frontend in your browser, and deploy the Arduino sketch to your ESP32 for end-to-end testing.
