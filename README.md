<h1 align="center">G-Wheel V1 - PC Server</h1>

<p align="center">
  <strong>The companion PC Server for the G-Wheel mobile steering wheel app.</strong>
</p>

---

**G-Wheel** transforms your Android smartphone into a zero-latency, high-performance racing wheel for your PC. This repository contains the standalone C# server application that receives high-speed sensor data from the mobile app and translates it into virtual Xbox 360 controller inputs using the ViGEm framework.

## 🏁 Features
- **Zero-Latency USB Mode**: Directly routes data over USB using ADB reverse tethering.
- **Wireless Wi-Fi Mode**: Play wirelessly over your local network using UDP.
- **Sub-millisecond Input Translation**: Processes 60Hz+ sensor data and accurately maps it to joystick axes and triggers.
- **Plug-and-Play UI**: A clean, dark-themed interface built specifically to get you racing in seconds.

---

## 📥 Installation

1. **Install ViGEm Bus Driver**:  
   This app requires the virtual controller driver to emulate an Xbox 360 controller on your PC.  
   👉 [Download and Install ViGEmBus](https://github.com/nefarius/ViGEmBus/releases)

2. **Download G-Wheel Server**:  
   Go to the [Releases page](../../releases) and download the latest `WheelServer.exe`.

3. **Get the Mobile App**:  
   Download the **G-Wheel** app from the Google Play Store (link coming soon!).

---

## 🏎️ How to Play

### Option 1: USB Mode (Recommended for Zero Latency)
*Note: Make sure USB Debugging is enabled on your Android device.*
1. Plug your phone into your PC via USB.
2. Launch `WheelServer.exe` and switch the Connection Mode to **USB**.
3. Click **START ENGINE**. *(The server will automatically map the connection via ADB under the hood!)*
4. Open the G-Wheel app on your phone, tap **USB START**, and start driving!

### Option 2: Wi-Fi Mode
1. Ensure your phone and PC are connected to the **same Wi-Fi network**.
2. Launch `WheelServer.exe` and switch the Connection Mode to **WiFi**.
3. Note the **Wi-Fi IP Address** displayed on the server.
4. Click **START ENGINE**.
5. Open the G-Wheel app on your phone, tap **WIFI START**, type in the IP Address, and start driving!

---
*Powered by [ViGEm](https://github.com/nefarius/ViGEmBus).*
