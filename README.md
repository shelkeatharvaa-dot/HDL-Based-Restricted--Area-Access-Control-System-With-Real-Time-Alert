# 🔐 Smart Restricted Area Access Control System

### HDL-Based Digital Door Security Using Altera MAX II CPLD

## 📌 About the Project

This project develops a smart electronic door security system using an Altera MAX II EPM240 CPLD. It allows authorized users to unlock a restricted area using a password. The system automatically verifies the password, controls the door lock and generates an alert when unauthorized access is attempted.

## ⚙️ System Capabilities

- Secure password authentication through a 4×3 keypad.
- Real-time password processing using CPLD logic.
- Automatic door locking and unlocking.
- LCD-based status and message display.
- Security alert after three consecutive wrong attempts.
- Password modification through the keypad.

## 🔩 Core Hardware

| Component | Purpose |
|---|---|
| EPM240 CPLD | Main processing and control unit |
| 4×3 Keypad | Password input |
| 16×2 I2C LCD | User information display |
| Relay Module | Door lock switching |
| Solenoid Lock | Physical door control |
| Buzzer | Unauthorized access alert |
| PCF8574T | LCD I2C interfacing |

## 🧠 How the System Works

**INPUT → PROCESSING → AUTHENTICATION → ACTION**

1. **Input:** User enters a security password.
2. **Processing:** CPLD scans the keypad and collects the digits.
3. **Authentication:** Entered password is compared with the stored password.
4. **Authorized:** Relay activates and the solenoid lock unlocks the door.
5. **Unauthorized:** Access is denied and the system counts incorrect attempts.
6. **Alert:** Buzzer activates after three consecutive incorrect attempts.

## 💻 Development Environment

- Hardware Description Language: Verilog HDL
- Development Platform: Altera MAX II EPM240 CPLD
- Design Software: Quartus II 13.0 SP1
- Programming Interface: USB-Blaster (JTAG)
- Display Communication: I2C

## 🚀 Future Development

- RFID and fingerprint-based authentication.
- IoT-based security monitoring.
- Mobile-based door access.
- Multi-user password management.
- Remote access notifications.

## 🎯 Project Objective

To develop a compact, reliable and hardware-based security system that improves restricted-area protection through automatic password authentication and real-time alert generation.

## 👨‍💻 Project Team

- Atharva Shelke
- Vaidhavi Marawar
- Arpita Tupe

**Domain:** Embedded Systems | Digital Electronics | CPLD | HDL Design
