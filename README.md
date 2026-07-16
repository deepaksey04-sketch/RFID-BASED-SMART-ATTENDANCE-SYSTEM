# RFID-Based Access Control System using LPC2129 (ARM7)

![Embedded C](https://img.shields.io/badge/Language-Embedded%20C-blue)
![ARM7](https://img.shields.io/badge/Microcontroller-LPC2129-green)
![Keil uVision](https://img.shields.io/badge/IDE-Keil%20uVision-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📖 Project Overview

This project implements an **RFID-Based Access Control System** using the **LPC2129 ARM7 microcontroller**. The system reads RFID tags/cards, verifies user credentials, and grants or denies access based on the stored information. It demonstrates embedded firmware development, serial communication, and RFID integration for secure access control applications.

---

## ✨ Features

- RFID card/tag detection
- Secure user authentication
- Fast and reliable tag reading
- UART-based communication
- Embedded C firmware development
- Easy to expand with LCD, buzzer, or relay modules

---

## 🛠 Hardware Requirements

- LPC2129 ARM7 Development Board
- RFID Reader Module
- RFID Tags/Cards
- USB-to-Serial Converter
- Power Supply
- Connecting Wires

---

## 💻 Software Requirements

- Keil uVision IDE
- Embedded C
- Flash Magic
- USB Driver (CP2102/FT232)

---

## 📂 Project Structure

```
RFID/
│── RFID.c              # Main application source code
│── Startup.s           # ARM7 startup assembly file
│── RFID.uvproj         # Keil uVision project
│── README.md
```

---

## ⚙️ Working Principle

1. The RFID reader detects a nearby RFID tag.
2. The tag ID is transmitted to the LPC2129 through UART.
3. The microcontroller compares the received ID with authorized IDs.
4. If the ID matches:
   - Access is granted.
   - The output device (LED/Relay/Buzzer) is activated.
5. If the ID does not match:
   - Access is denied.
   - An indication is provided to the user.

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/yourusername/RFID-Based-Access-Control-System.git
```

### Open the Project

1. Launch **Keil uVision**.
2. Open `RFID.uvproj`.
3. Build the project.
4. Generate the HEX file.
5. Program the LPC2129 using Flash Magic.
6. Reset the board and test with RFID cards.

---

## 🔧 Technologies Used

- Embedded C
- ARM7 LPC2129
- UART Communication
- RFID Technology
- Keil uVision
- Flash Magic

---

## 📌 Applications

- Smart Door Lock Systems
- Employee Attendance System
- Student Identification
- Library Access Control
- Office Security
- Industrial Access Management

---

## 📸 Future Improvements

- LCD Display Integration
- EEPROM Database Storage
- Password + RFID Authentication
- IoT-Based Remote Monitoring
- GSM Notification System
- Fingerprint + RFID Authentication

---

## 👨‍💻 Author

**Abinesh R**

- Electronics and Communication Engineering
- Passionate about Embedded Systems and IoT

GitHub: https://github.com/deepaksey04-sketch

---

## ⭐ If you found this project useful, don't forget to star the repository!

