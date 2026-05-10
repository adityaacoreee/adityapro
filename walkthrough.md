# IoT Fire Detection Web Application Walkthrough

The IoT Fire Detection system has been successfully built and verified!

## Accomplishments

1. **Node.js Backend Setup:** 
   - Created an Express server that listens for `POST /alert` requests.
   - Initialized Socket.IO to enable real-time bidirectional event-based communication.
   - Installed all required dependencies (`express`, `socket.io`, `cors`).
   - Validated backend functionality with an automated test to simulate sensor input.

2. **Real-time Web Dashboard:**
   - Designed a responsive, modern dark-mode interface with a focus on UI/UX.
   - Uses `socket.io-client` to listen to updates instantly without page reloads.
   - Displays device IDs with pulsating visual alerts ("FIRE DETECTED") and audible alarms when a fire is simulated or triggered by the ESP32.
   - Tracks the timestamp of the last update from each specific sensor.

3. **ESP32 Sensor Code:**
   - Authored the Arduino `esp32_fire_sensor.ino` code.
   - Designed it to connect to WiFi and read a digital sensor pin (GPIO 14).
   - Immediately dispatches a JSON payload via HTTP POST to the backend upon state change (Fire/Safe).
   - Added periodic health checks.

4. **Documentation:**
   - Authored a comprehensive `README.md` containing straightforward instructions for setting up the ESP32 and launching the application servers.

5. **Android APK Build:**
   - Successfully packaged the web application into a native Android APK using Capacitor.
   - Configured local notifications to alert users even when the app is in the background.
   - Built the debug APK using Gradle, ensuring it's ready for mobile testing.

## How to use it

1. Start your backend server from your workspace:
   ```bash
   cd d:\anti\backend
   npm start
   ```
2. Navigate to `http://localhost:3000` in your web browser to view the active dashboard.
3. Use the Arduino IDE to configure the `esp32_fire_sensor.ino` file with your WiFi credentials and your computer's IP address. Flash it to your ESP32 to see live real-time metrics!
4. **Mobile App:** Install the generated APK on your Android device:
   - Path: `d:\anti\frontend\android\app\build\outputs\apk\debug\app-debug.apk`
   - Ensure your phone is on the same Wi-Fi network as the server (`10.184.9.107`).
