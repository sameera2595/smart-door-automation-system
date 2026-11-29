# 🚪 Smart Door Automation System using Arduino UNO

A simple password-based **smart door automation system** developed using **Arduino UNO, an ultrasonic sensor, a keypad, a servo motor, and a 16×2 LCD with I2C module**. The ultrasonic sensor detects a person approaching the door. The LCD prompts the user to enter a password, and the system verifies the password before operating the door and indoor-light output.

---

## 📸 Project Preview

Add your actual circuit diagram and project photographs to the `images` folder, then update the filenames below if required.

![Circuit Diagram](images/circuit-diagram.png)

![Project Model](images/prototype.jpg)

![Working Model](images/working.jpg)

---

## 🔧 Components Used

- Arduino UNO
- HC-SR04 Ultrasonic Sensor
- 4×4 Matrix Keypad
- Servo Motor
- 16×2 LCD Display with I2C Module
- Relay Module or low-voltage LED for the indoor-light demonstration
- Breadboard and jumper wires
- Suitable regulated power supply
- USB cable for programming the Arduino

---

## ⚙ Working Principle

- The **ultrasonic sensor** continuously measures the distance in front of the door.
- When a person approaches within approximately **50 cm**, the LCD displays `Enter Password`.
- The user enters the password **2356** using the keypad and presses `#` to submit it.
- The `*` key clears the entered digits if the user makes a mistake.
- The Arduino UNO compares the entered password with the stored password.
- If the password is correct, the LCD displays `Access Granted`, the **servo motor rotates to 90°** to open the door, and the indoor-light output turns ON.
- After the configured door-open time, the servo returns to 0° and the indoor-light output turns OFF.
- If the password is incorrect, the LCD displays `Access Denied` and the door remains locked.

---

## 🔌 Pin Connections

The included sample sketch uses the following pin configuration. Change the code if your actual hardware connections are different.

| Component | Arduino UNO pin |
|---|---:|
| Keypad rows R1–R4 | D2, D3, D4, D5 |
| Keypad columns C1–C4 | D6, D7, D8, D9 |
| Servo signal | D10 |
| Relay / indoor-light output | D11 |
| Ultrasonic TRIG | A0 |
| Ultrasonic ECHO | A1 |
| LCD SDA | A4 |
| LCD SCL | A5 |
| LCD I2C address in sample code | 0x27 |

Connect all module grounds to Arduino GND. Power the servo using a suitable regulated supply if it requires more current than the Arduino board can provide, and connect the external supply ground to Arduino GND. Check your LCD I2C address; some modules use `0x3F` instead of `0x27`.

**Safety:** Use a low-voltage LED or a properly rated relay module for the light demonstration. Never connect mains wiring directly to an Arduino pin or an unprotected breadboard circuit.

---

## 🖥 How to Use

1. Install the **Keypad** and a compatible **LiquidCrystal_I2C** library in the Arduino IDE. The Servo library is included with the Arduino AVR board package.
2. Open `code/smart_door.ino` in the Arduino IDE.
3. Check that the keypad layout, LCD I2C address, and pin connections match your hardware.
4. Upload the code to Arduino UNO.
5. Power the circuit using suitable regulated supplies.
6. Move within approximately 50 cm of the ultrasonic sensor.
7. Enter the password `2356` on the keypad and press `#`.
8. Observe the servo movement and indoor-light output. Try an incorrect password to test the access-denied response.

---

## 📂 Code File

- [Smart Door Automation Arduino Code](code/smart_door.ino)

---

## 🧠 Learning Outcomes

- Interfacing an ultrasonic sensor with Arduino UNO
- Reading keypad input and implementing password verification
- Controlling a servo motor using a microcontroller
- Interfacing a 16×2 LCD using I2C communication
- Controlling an output through a relay module or low-voltage LED
- Implementing basic access-control logic
- Integrating and testing multiple hardware components

---

## 💡 Project Inspiration

This project was developed to demonstrate a simple automated access-control system. By combining proximity detection, password authentication, and servo-based door operation, it shows how embedded systems can be used to automate basic entry mechanisms.

It is useful for:

- Learning microcontroller-based automation
- Understanding sensor and actuator interfacing
- Practising keypad-based password authentication
- Demonstrating embedded hardware integration
- Academic projects and engineering exhibitions

---

## 🔮 Future Improvements

- Add a facility to change the default password.
- Add an alarm or temporary lockout after repeated incorrect attempts.
- Integrate RFID or BLE-based authentication as an additional access option.
- Log access events with timestamps.
- Design a compact door enclosure and mounting fixture using Fusion 360 or similar CAD software.
- Add battery backup and power-failure handling.

---

## 📢 Author

Project by **Sameera Suthapalli**  
GitHub: [sameera2595](https://github.com/sameera2595)

💬 Feel free to raise an issue or connect for project-related discussion!

