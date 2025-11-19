# Mechatronics-ArduinoUNO
Arduino UNO Mechatronics Experiment | Sensor + Actuator Interface
# ⚙️ Mechatronics Lab 1 – Arduino UNO  
**Course:** Mechatronics Systems Laboratory  
**Author:** Vamshikrishna Gadde
**Institution:** Arizona State University  
 

![Arduino UNO](https://img.shields.io/badge/Hardware-Arduino_UNO-blue)
![Language](https://img.shields.io/badge/Language-C%2FC%2B%2B-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📘 Overview
This project introduces **Arduino-based mechatronic system design**, focusing on sensor data acquisition, actuator control, and embedded system interfacing.  
The experiment demonstrates how basic **control logic** can be implemented on Arduino UNO for real-time operation.

---

## 🧩 Repository Structure
```
Mechatronics-Lab1-ArduinoUNO/
├── report/
│   └── Mechatronics_LAB1_G15.pdf
├── code/
│   └── lab1_arduino.ino
├── results/
│   ├── wiring_diagram.png
│   ├── setup_photo.jpg
│   └── output_graph.png
└── README.md
```

---

## 🔧 Components Used
| Component | Description |
|------------|-------------|
| **Arduino UNO R3** | Microcontroller board (ATmega328P) |
| **Breadboard + Jumpers** | Circuit prototyping |
| **Resistors** | Signal conditioning |
| **Sensors (e.g., LDR, Potentiometer)** | Analog input sensing |
| **LED / DC Motor / Buzzer** | Actuator for output control |

---

## ⚙️ Circuit Overview
1. Connect the **sensor output** to analog pin A0.  
2. Drive an **LED** or **DC motor** using PWM (pin 9 or 10).  
3. Display serial output for debugging.

**Example Arduino Sketch:**
```cpp
int sensor = A0;
int led = 9;
int val = 0;

void setup() {
  Serial.begin(9600);
  pinMode(led, OUTPUT);
}

void loop() {
  val = analogRead(sensor);
  int pwm = map(val, 0, 1023, 0, 255);
  analogWrite(led, pwm);
  Serial.println(val);
  delay(100);
}
```

---

## 📊 Results & Demonstration
| Observation | Description |
|--------------|-------------|
| LED Brightness | Increases proportionally with sensor input |
| Serial Output | Displays live sensor values |
| Response Time | ~100 ms refresh |
| System Stability | Smooth analog-to-PWM transition |

📺 **Demonstration Video:**  
- [Experiment Video](https://drive.google.com/file/d/1m2b9uwH9p0ARl3sH76f5n2ISCHBe-spB/view?usp=sharing)  
- [Project Folder](https://drive.google.com/drive/folders/1roCnDtecXYxeIJ5wn6GeE-0MhIWF7WEI?usp=drive_link)

---

## 🧠 Key Learnings
- Understanding **analog-to-digital conversion** and **PWM output**.  
- Basics of **sensor calibration**.  
- Using **Serial Monitor** for data verification.  
- Team collaboration in hardware-software integration.

---

## 🧩 Lucid Motors / Tesla Relevance 🌟
Demonstrates:
- **Hands-on embedded control system development**  
- **Microcontroller-based actuation and feedback**  
- **System modeling foundation** for vehicle electronics / hardware prototyping.  

---

## 👤 Author
**Vamshikrishna Gadde**  
📧 vgadde5@asu.edu  
🔗 [LinkedIn](https://www.linkedin.com/in/vamshikrishna-gadde9999/)  
💻 [GitHub](https://github.com/GVK-Engine/VAMSHIKRISHNA-GADDE)

---

## 🪪 License
MIT License – Free for educational and research purposes.
