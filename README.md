# ❤️ ECG Monitor using ESP32

A real-time ECG monitoring system built using **ESP32** and the **AD8232 ECG sensor**. The system captures ECG signals and displays them on an **OLED display** and a **web dashboard**, with real-time BPM monitoring.

## 📌 Overview

This project is designed to monitor ECG signals in real time using an ESP32 microcontroller and AD8232 ECG sensor. It provides live ECG waveform visualization, heart-rate calculation, and wireless monitoring through a web dashboard.

## ✨ Features

* 📈 Real-time ECG waveform monitoring
* ❤️ BPM (Heart Rate) calculation
* 🖥️ OLED display for ECG data
* 🌐 Web-based ECG dashboard
* ⚡ Real-time WebSocket communication
* 🔄 Simulation Mode and Live Mode
* 📶 Wireless monitoring using ESP32

## 🔌 Hardware Requirements

* ESP32 DOIT DevKit V1
* AD8232 ECG Sensor
* SSD1306 OLED Display
* ECG Electrodes
* Jumper Wires
* USB Cable

## 🛠️ Technologies Used

* **Microcontroller:** ESP32
* **Programming:** Arduino C/C++
* **ECG Sensor:** AD8232
* **Display:** SSD1306 OLED
* **Communication:** Wi-Fi & WebSocket
* **Frontend:** HTML, CSS, JavaScript

## 🌐 Network Configuration

The ESP32 creates its own Wi-Fi access point:

* **Wi-Fi SSID:** `ECG_MONITOR`
* **ESP32 IP Address:** `192.168.4.1`
* **WebSocket:** `ws://192.168.4.1:81`

## 🚀 How to Run

### 1. Upload the Code

Open `ECG.ino` in Arduino IDE and upload it to the ESP32.

### 2. Connect to ESP32 Wi-Fi

Connect your computer or mobile device to:

`ECG_MONITOR`

### 3. Open the Web Dashboard

Open `index.html` in your browser.

### 4. Connect

Click the **CONNECT** button to establish communication with the ESP32 and view the real-time ECG waveform.

## 📊 Output

The system provides:

* Real-time ECG waveform
* BPM / heart-rate display
* ECG signal strength
* OLED ECG visualization
* Web dashboard visualization

## ⚠️ Important Note

This project is intended for **educational and experimental purposes only**. It is not a medical diagnostic device. Proper electrode placement and stable connections are required for reliable ECG signal acquisition.

## 🔮 Future Improvements

* 📱 Mobile application integration
* ☁️ Cloud-based ECG data storage
* 🤖 AI-based arrhythmia detection
* 📊 ECG data analysis and reporting
* 🗄️ Database integration
* 🔔 Abnormal heart-rate alerts

## 👨‍💻 Project Purpose

This project demonstrates the integration of **embedded systems, biomedical sensing, IoT communication, and web technologies** to build a real-time ECG monitoring solution.



⭐ If you find this project useful, consider giving the repository a **star**!
