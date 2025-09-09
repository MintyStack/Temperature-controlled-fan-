# Temperature-controlled-fan-# 🌡️ Temperature Controlled Fan using Arduino

This project is an **automatic fan control system** built with **Arduino Uno**,  
which turns a cooling fan ON or OFF based on the room temperature.  
It uses a **DHT11 temperature sensor** to measure temperature, and results are displayed on a **16x2 LCD**.

---

## ⚙️ Features
- Reads **temperature** in Celsius from DHT11 sensor
- Displays **temperature + fan status** on LCD
- Fan automatically turns **ON** if temperature ≥ 30°C
- Fan turns **OFF** if temperature < 30°C
- Optional buzzer for alert indication

---

## 🔧 Components Used
- Arduino Uno R3  
- DHT11 Temperature & Humidity Sensor  
- 16x2 LCD Display (I2C module)  
- 5V DC Cooling Fan (controlled via transistor/MOSFET)  
- Buzzer (optional)  
- 10k Potentiometer (for LCD contrast)  
- Jumper Wires & Breadboard  

---

## 📡 Circuit Diagram
Add your circuit diagram here:  
`/Hardware/Circuit_Diagram.png`

---

## 💻 Code
The Arduino source code is inside the **/Code** folder:  
[👉 temp_controlled_fan.ino](Code/temp_controlled_fan.ino)

---

## 🚀 Future Improvements
- Control **fan speed with PWM** instead of just ON/OFF  
- Add humidity control  
- IoT dashboard integration for remote monitoring  

---

## 📜 License
This project is open-source. Feel free to use and modify it.
