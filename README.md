# HDL-Based-Restricted--Area-Access-Control-System-With-Real-Time-Alert 
HDL-Based Restricted Area Access Control System is a password-based security project implemented using VHDL on the Altera MAX II EPM240 CPLD. It uses a 4×3 keypad for password entry, a relay for door locking/unlocking, LEDs for access indication, and a buzzer for unauthorized access alerts. The system provides reliable and secure access control for restricted areas.
# HDL-Based Restricted-Area Access Control System with Real-Time Alert

## Features

- Password-based door security system
- 4×3 matrix keypad for password entry
- Automatic password verification
- Relay-based door locking and unlocking
- 16×2 I2C LCD display
- Buzzer alert after three incorrect attempts
- Password-change facility
- Automatic door unlocking for a predefined time

## Hardware Components

| Component | Quantity |
|---|---:|
| Altera MAX II EPM240 CPLD | 1 |
| 4×3 Matrix Keypad | 1 |
| 16×2 LCD Display | 1 |
| PCF8574T I2C Module | 1 |
| Relay Module | 1 |
| Solenoid Door Lock | 1 |
| Buzzer | 1 |
| 12V Power Supply | 1 |
| Connecting Wires | As required |

## Software Requirements

- Quartus II 13.0 SP1
- Verilog HDL
- USB-Blaster Programmer

## Working Principle

1. The user enters a password using the 4×3 keypad.
2. CPLD detects and processes the entered password.
3. The system compares it with the stored password.
4. If correct, the relay activates and unlocks the door.
5. If incorrect, access is denied.
6. After three consecutive incorrect attempts, the buzzer generates an alert.
7. The LCD displays system messages and status.

## Repository Structure

- `src/` - HDL source code
- `hardware/` - Hardware connections and component details
- `docs/` - Circuit diagrams and project photographs
- `README.md` - Project documentation

## Future Improvements

- Fingerprint authentication
- RFID-based access control
- Mobile application integration
- Remote security monitoring
- Multiple-door access control

## Authors

- Vaidhavi Marawar
- Arpita Tupe
- Atharva Shelke

Developed as a major engineering project using CPLD technology and HDL-based digital logic.
