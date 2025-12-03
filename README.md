# STM32 Distance Meter (HC-SR04 + I2C LCD 16x2)

A digital distance meter project built on the **STM32F429I-DISC1** development board. It measures distance using an ultrasonic sensor and displays the real-time data on an LCD screen. Features a unit conversion toggle (Centimeters/Inches) using the onboard User Button.

## 📝 Description

This application interfaces an **HC-SR04** ultrasonic sensor with the STM32 microcontroller. It sends a trigger pulse and measures the echo duration to calculate the distance to an object.
The results are displayed on a **16x2 LCD** connected via an I2C backpack (PCF8574). The user can switch between metric (cm) and imperial (in) units instantly by pressing the blue User Button on the board.

The timing logic uses the **DWT (Data Watchpoint and Trace) Cycle Counter** for high-precision microsecond delays and measurements, avoiding the need for a dedicated timer peripheral for the echo reading.

## 🛠 Hardware Required

  * **Development Board:** STM32F429I-DISC1 (Discovery Board)
  * **Sensor:** HC-SR04 Ultrasonic Ranging Module
  * **Display:** LCD 16x2 with I2C Interface (PCF8574)
  * **Resistors:** 1kΩ and 2kΩ (for voltage divider)
  * **Misc:** Breadboard, Jumper Wires

## 🔌 Pinout Configuration

The project is configured with the following connections:

| Component | Pin Name | STM32 Pin | Port | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **HC-SR04** | TRIG | **PB0** | GPIOB | Output Signal (3.3V) |
| **HC-SR04** | ECHO | **PB1** | GPIOB | Input Signal (**Requires 5V to 3.3V Divider**) |
| **LCD I2C** | SDA | **PC9** | GPIOC | I2C3 Data |
| **LCD I2C** | SCL | **PA8** | GPIOA | I2C3 Clock |
| **Button** | User | **PA0** | GPIOA | Unit Toggle |

> **⚠️ CRITICAL WARNING:** The HC-SR04 ECHO pin outputs a **5V** signal. The STM32 pins are generally 3.3V. Connecting the Echo pin directly to the microcontroller may damage it. You **MUST** use a voltage divider (e.g., 1kΩ resistor from Echo to Pin, and 2kΩ resistor from Pin to Ground) to lower the voltage to \~3.3V.

## ⚙️ How It Works

1.  **System Init:** Initializes HAL, System Clock (180MHz), GPIOs, I2C3, and the DWT Cycle Counter.
2.  **Triggering:** The MCU sends a 10µs HIGH pulse to the `TRIG` pin.
3.  **Measuring:** The code waits for the `ECHO` pin to go HIGH and counts the microseconds until it goes LOW.
4.  **Calculation:**
      * Speed of sound ≈ 343 m/s (0.0343 cm/µs).
      * Formula: `Distance (cm) = (Time_us / 2) / 29.1` or approx `Time_us / 58`.
5.  **Unit Conversion:**
      * The User Button (PA0) status is polled.
      * On press, a flag toggles between `cm` and `inch`.
      * If inches are selected: `Distance_in = Distance_cm / 2.54`.
6.  **Display:** The result is formatted and sent via I2C to the LCD.

## 📂 Project Structure

  * **`Core/Src/main.c`**: Contains the main application loop, DWT timer logic, and sensor readout functions.
  * **`Core/Src/lcd16x2_i2c.c`**: Driver implementation for the I2C LCD commands.
  * **`Core/Inc/lcd16x2_i2c.h`**: Header file for the LCD driver.

## 🚀 How to Run

1.  Clone this repository.
2.  Open the project in **Keil uVision** (MDK-ARM) or **STM32CubeIDE**.
3.  Compile the code (`F7`).
4.  Connect the STM32F429I-DISC1 board via USB (ST-LINK).
5.  Flash the code (`F8` or Run).
6.  Connect the hardware as per the Pinout table.

## 📜 License

This project is open-source. Feel free to use and modify it for educational or personal purposes.

-----

*Project created for the Microcontrollers Laboratory.*
