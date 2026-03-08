# ER BOT Control Center

## Run in VS Code

1. Extract the zip.
2. Open the folder in VS Code.
3. Open Terminal.
4. Run: npm install
5. Run: npm run dev
6. Open the localhost link shown in terminal.

## Connect to robot
1. Upload the ESP32 server code.
2. Open Arduino Serial Monitor at 115200.
3. Copy the ESP32 IP address.
4. Paste that IP into the website.
5. Click Connect Robot.

## ESP32 endpoints expected
- GET /status
- POST /command