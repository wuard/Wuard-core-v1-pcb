# 🔐 Wuard Core v1
[![License: CERN-OHL-S](https://img.shields.io/badge/License-CERN--OHL--S--2.0-blue.svg)](LICENSE.txt)
[![Hardware](https://img.shields.io/badge/Type-Open--Hardware-orange)]()
![wuard-cre-v1](./Output/images/wuard-core-v1-name.png)  
*Wuard Core v1 development board (top view)*

---

## 📌 Overview

The **Wuard Core v1** is a compact [HSM](https://en.wikipedia.org/wiki/Hardware_security_module) development board designed to empower makers, researchers, and developers working on **security** and **cryptography** based projects.
It is one of the first open-source cryptographic coprocessor development boards built around the [Tropic01](https://tropicsquare.com/tropic01) by [TropicSquare](https://tropicsquare.com).  

- **Dimensions:** 19.85 mm × 17.78 mm (0.78 in × 0.7 in)  
- **Form factor:** Breadboard-friendly (pitch: 2.54 mm standard for prototyping) 
- **Variants:** Available with through-hole pads or pin headers  

---

## ⚙️ Hardware Specifications

- **MCU:** Raspberry Pi RP2354A  
- **Security Coprocessor:** [Tropic01](https://tropicsquare.com/tropic01)
- **Interfaces:**
  - ✅ **UART** (TX, RX) for sending commands and interacting with the module. 
  - ✅ **GPIO** (GPIO) for general purpose input/output.
  - ✅ **WORK LED** (WORK) indicates when the module performing an operation. 
  - ✅ **SWD** (SWD, SWC) for debugging.
  - ✅ **USB** (D+, D-) for programming.
  - 🔜 **I²C** (SDA, SCL) support coming soon.
- **Form factor:** Breadboard pitch: 2.54 mm.
- **Power supply:** Vin (5-8 V) regulated to 3.3 V by onboard LDO. Estimated consumption < 300 mA (to be confirmed).

---

## 🔑 Purpose

The goal of this board is to provide a **ready-to-use hardware security development module** for makers and engineers. With the combination of the **RP2354A MCU** and the **Tropic01 secure element**, developers can experiment with **cryptographic operations**, **secure communication**, and **hardware-level security** features.  

Examples of potential use cases:  
- 🔐 Secure key storage   
- ✍️ Cryptographic signature generation   
- ✅ Authentication protocols   
- 🎲 Random number generation
- 🔒 Secure boot prototyping
- 🌐 IoT device authentication

---

## 🖥️ Firmware

The firmware for Wuard Core v1 is **under development** and will be released soon.  
Stay tuned for updates in this repository!  

---

## 📷 Gallery

Top view | Bottom view
:---:|:---:
![Top](./Output/images/wuard-core-v1-front.png) | ![Bottom](./Output/images/wuard-core-v1-bottom.png)

🔩 | Through-hole version | 🔩
:---:|:---:|:---:|
![Through-hole](./Output/images/wuard-core-v1-perspect1.png)| ![Bottom](./Output/images/wuard-core-v1-bottom.png)| ![Through-hole](./Output/images/wuard-core-v1-perspect2.png)

📌 | Pin-header version | 📌
:---:|:---:|:---:|
![Pins](./Output/images/wuard-core-v1-withpins-front.png) | ![Pins](./Output/images/wuard-core-v1-withpins-bottom.png) | ![Pins](./Output/images/wuard-core-v1-withpins-perspect.png)

---

## 🚀 Getting Started

1. Connect the board to your computer via **UART**.  
2. Open a serial terminal (115200 baud recommended).  
3. Send commands to interact with the **Tropic01 secure coprocessor**.  
4. Future support for **I²C** will allow even more flexibility.  

---

## 📂 Repository Structure

**wuard-core-v1/**

├── **Library/** # Project library containing symbols, footprints, and 3D models of the components used on the board

├── **Output/** # Manufacturing outputs: Bill of Materials (BOM), Gerber files and a KiCad component (symbol, footprint and 3D)

├── **.kicad_** # KiCad project files (schematics, PCB layout, project settings)

└── **README.md** # Project documentation

---

## 🧩 KiCad Component

Inside this repository you will also find a **KiCad component package** ready to use in your own projects.  

📂 Path: `Output/kicad-component`  

This folder contains:  
- 📐 **Symbol** – for use in KiCad schematics  
- 🦶 **Footprint** – both SMD and THT (with pins) versions  
- 🎨 **3D model** – matching the footprint for 3D visualization and mechanical checks  

👉 You can directly add these files to your personal KiCad library and start designing with the **Wuard Core v1** module.

---

## 📜 License

Copyright &copy; 2025 Wuard.  
Developed by Wuard.

This hardware design is licensed under the
**CERN Open Hardware Licence Version 2 - Strongly Reciprocal**.

You are free to use, modify, manufacture and distribute this project under the
terms of the [CERN-OHL-S-2.0](LICENSE.txt) license.

---

## 🤝 Contributing

Contributions are welcome!  
If you want to improve documentation, firmware, or hardware, feel free to fork the repo and open a PR.  

---

## 🌍 About Wuard

![Wuard](./Output/images/wuard-core-v1-wuard.png)

**Wuard** is dedicated to creating open and **accessible solutions for hardware development** focused on security via cryptography.

🔗 [Website](https://wuard.io) | ✉️ Contact: info@wuard.io