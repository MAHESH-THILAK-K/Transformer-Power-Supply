---

# Transformer Power Supply – Regulated 5V PCB

A **linear transformer-based power supply** designed to provide a **stable 5 V DC output** using a bridge rectifier, filtering stage, protection components, and an **LM7805 linear regulator**.
This design is suitable for **microcontroller boards, embedded systems, and low-noise electronics**.

---

## 📌 Key Features

### AC Input Stage

* Screw terminal input for **AC secondary connection**
* **RC snubber network** (225K + 2.2 µF) for surge and noise suppression
* Designed for **step-down transformer output**

### Rectification

* **Full bridge rectifier** using 4× **1N4007 diodes**
* Converts AC input into pulsating DC
* High reverse voltage tolerance for reliability

### Filtering & Smoothing

* **1000 µF electrolytic capacitor** for ripple reduction
* **0.1 µF ceramic capacitor** for high-frequency noise filtering
* Clean DC rail before regulation stage

### Protection & Indication

* **Zener diode protection** for over-voltage clamping
* Series resistors for current limiting
* **Power-ON LED indicator** with current-limiting resistor

### Voltage Regulation

* **LM7805 (TO-220 package)** linear regulator
* Stable **5 V DC output**
* Built-in thermal shutdown and short-circuit protection

### Output Stage

* **470 µF output capacitor** for load transient stability
* Screw terminal connector for easy 5 V output access
* Suitable for low-to-moderate current loads

---

## 🧩 Major Components Used

* **LM7805** – 5 V linear voltage regulator
* **1N4007** – Rectifier diodes
* **Zener Diodes** – Voltage protection
* **Electrolytic Capacitors** – Bulk filtering
* **Ceramic Capacitors** – Noise suppression
* **LED + Resistor** – Power indication
* **Screw Terminals** – Input/output connections

---

## 🛠️ Working Principle

1. **AC voltage** from a step-down transformer is fed through the input terminal.
2. The **bridge rectifier** converts AC to DC.
3. Filter capacitors smooth the rectified waveform.
4. Zener diodes protect against abnormal voltage rise.
5. The **LM7805 regulator** delivers a constant **5 V DC output**.
6. Output capacitor ensures stability under load changes.

---

## 📂 Repository Structure

```
Transformer-Power-Supply/
│
├── README.md              # Project documentation
├── LICENSE                # Open-source license
├── Schematic/             # KiCad schematic files
├── PCB/                   # PCB layout files
├── Gerber/                # Manufacturing-ready Gerber files
└── Images/                # Schematic & PCB renders
```

---

## ⚙️ Electrical Specifications

* Input: **AC from step-down transformer**
* Output: **5 V DC regulated**
* Regulator: **LM7805**
* Topology: **Linear regulated power supply**
* Application: Embedded systems, logic circuits, development boards

---

## 🏭 Manufacturing

The **Gerber files** include:

* Top & bottom copper layers
* Solder mask
* Silkscreen
* Drill files
* Board outline

Compatible with PCB manufacturers such as **JLCPCB**, **PCBWay**, and **OSH Park**.

---

## 📸 Images & Diagrams

* Complete schematic
* PCB layout
* 3D board render (optional)

Located in the `Images/` directory.

---

## 📜 License

This project is **open-source**.
You may use **MIT** or **Apache-2.0** depending on distribution requirements.

---

## 🙌 Contributions

Design improvements, protection enhancements, and documentation updates are welcome.
Feel free to open **Issues** or submit **Pull Requests**.

---

## 📧 Contact

For questions, design feedback, or collaboration, please open an issue in this repository.

---
