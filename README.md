# RFID Secure Access Control and Authentication System (PIC16F877A)

<div align="center">

[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-00f0ff?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ALWINTR/RFID-Secure-Access-Control-and-Authentication-System-PIC16F877A)
[![Developer](https://img.shields.io/badge/Developer-Alwin_T_R-0284c7?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alwintr)
[![Portfolio](https://img.shields.io/badge/Portfolio-alwintr.github.io-00f0ff?style=for-the-badge&logo=googlechrome&logoColor=black)](https://alwintr.github.io)
[![License](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](LICENSE)

</div>

> High-security embedded hardware access validator powered by Microchip PIC16F877A, featuring 125kHz RFID card reader, internal EEPROM credential whitelist, 16x2 LCD status, and electronic strike relay.

---

## 📌 Executive Overview

High-security embedded hardware access validator powered by Microchip PIC16F877A, featuring 125kHz RFID card reader, internal EEPROM credential whitelist, 16x2 LCD status, and electronic strike relay. This repository contains production-ready firmware implementations, hardware wiring pinouts, signal conditioning routines, and real-time telemetry pipelines engineered for reliable physical operation.

- **Primary Domain**: Embedded Firmware
- **Microcontroller & Hardware Core**: PIC16F877A
- **Specialization**: Embedded Security
- **Live Specs & BOM Viewer**: [alwintr.github.io](https://alwintr.github.io)

---

## 📐 System Architecture & Signal Flow

```
[ 125kHz RFID Card ] ===> [ EM-18 Reader Module ]
                                 | 9600 Baud Serial Stream
                                 v
+--------------------------------------------------------------+
|                Microchip PIC16F877A (20MHz)                  |
|  - Hardware USART Rx ISR       - Internal EEPROM Whitelist   |
|  - 3-Attempt Lockout Counter   - Multi-State Security Logic  |
+--------------------------------------------------------------+
        |                                        |
        v                                        v
+-----------------------+              +-----------------------+
|  16x2 Alphanumeric    |              |  ULN2003 Driver Relay |
|  HD44780 LCD (4-Bit)  |              |  ==> 12V Door Strike  |
+-----------------------+              +-----------------------+
```

---

## 📋 Hardware Bill of Materials (BOM)

| Component Name | Operating Voltage | Interface / Functionality |
| :--- | :--- | :--- |
| **PIC16F877A Microcontroller** | `5V DC` | 20MHz clock, 8KB Flash, 256B EEPROM |
| **EM-18 RFID Reader Module** | `5V DC` | 125kHz RF receiver with UART output |
| **16x2 HD44780 LCD Display** | `5V DC` | Alphanumeric UI in 4-bit parallel mode |
| **12V SPDT Relay Module** | `5V Coil / 12V Contact` | Solenoid door strike driver |
| **5V Piezo Buzzer & Dual LEDs** | `5V DC` | Access granted / denied indicators |

---

## 🔌 Circuit Pinout & Microcontroller Interconnect

| MCU Pin / Channel | Peripheral Pin | Signal Function / Bus |
| :--- | :--- | :--- |
| `PIC Pin 26 (RC7/RX)` | `EM-18 TX Out` | Hardware USART Rx Interrupt |
| `PIC Pin 19..22 (RD4..RD7)` | `LCD D4..D7` | Parallel Data 4-Bit Nibble |
| `PIC Pin 15, 16 (RC0, RC1)` | `LCD RS, EN` | Control Line Drivers |
| `PIC Pin 33 (RB0/INT)` | `Relay Driver Input` | Access Strike Output Gate |
| `PIC Pin 34 (RB1)` | `Piezo Buzzer Gate` | Audio Alert Pulse Frequency |

---

## ⚙️ Firmware Architecture & Control Logic

Bare-metal Embedded C written with MPLAB XC8 compiler, utilizing USART receive interrupts, EEPROM tag memory validation, and timed lock disengagement.

### Key Firmware Capabilities:
- **Zero-Blocking Architecture**: Real-time non-blocking scheduling eliminating delay() deadlocks.
- **Hardware Interrupt Servicing**: Microsecond-precision edge-triggered pulse detection and safety shutoffs.
- **Diagnostic Telemetry**: Continuous serial datastreaming and state-machine transition logging.

---

## 📁 Repository Structure

```
RFID-Secure-Access-Control-and-Authentication-System-PIC16F877A/
├── .gitignore
├── LICENSE
├── RFID-Based Secure Access Control System (PIC16F877A)
└── README.md
```

---

## 🚀 Build & Deployment Instructions

### 1. Hardware Assembly
- Verify common system ground across all microcontrollers, drivers, and peripheral sensor boards.
- Ensure dedicated power supply rails match the operating voltage specified in the Hardware Bill of Materials.

### 2. Firmware Compilation & Flashing
```bash
# Clone the repository
git clone https://github.com/ALWINTR/RFID-Secure-Access-Control-and-Authentication-System-PIC16F877A.git

# Navigate to the project directory
cd RFID-Secure-Access-Control-and-Authentication-System-PIC16F877A
```

- Open the project in **Arduino IDE**, **PlatformIO**, or **ESP-IDF**.
- Select the target board configuration and COM port.
- Compile and upload firmware directly to the microcontroller.

---

## 👨‍💻 Author

**Alwin T R** — Robotics & Automation Engineer  
- 💼 **LinkedIn**: [linkedin.com/in/alwintr](https://www.linkedin.com/in/alwintr)  
- 🌐 **Interactive Portfolio**: [alwintr.github.io](https://alwintr.github.io)  
- 🐙 **GitHub**: [github.com/ALWINTR](https://github.com/ALWINTR)  
- ✉️ **Direct Email**: [alwintr2003@gmail.com](mailto:alwintr2003@gmail.com)

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
