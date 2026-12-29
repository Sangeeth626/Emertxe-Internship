# Emertxe Embedded Systems Internship – STM32

## Overview
This repository contains the firmware modules, peripheral drivers, and final capstone project developed during my **Embedded Systems Internship at Emertxe**. 

The primary focus of this internship is building a **Smart Realtime Patient Monitoring & Alerting System** using the **STM32F401RE (ARM Cortex-M4)** microcontroller, simulated via **PICSimLab**, and interfaced with a real-time **Python dashboard**.

---

## Tech Stack & Tools
* **Microcontroller:** STM32 Nucleo-F401RE (ARM Cortex-M4)
* **Programming Languages:** Embedded C, Python
* **IDE & Simulation:** STM32CubeIDE, PICSimLab, Virtual Serial Port Emulator (VSPE)
* **Peripherals & Protocols:** GPIO, UART, ADC, Timers, Interrupts

---

## Repository Structure

### 1. Peripheral Practice Modules
Foundational firmware exercises built to interface and test STM32 peripherals before system integration:
* **`01.LED_Toggle/`** – Digital output control and blocking delay timing using GPIO pins.
* **`02.UART/`** – Serial communication configuration (`8-N-1`) for transmitting and receiving data between the STM32 and a PC terminal.
* **`03.GPIO_NonBlocking_Blink/`** – Non-blocking LED toggling using `HAL_GetTick()` for responsive multitasking without `HAL_Delay()`.
* *(Upcoming)* **`04.ADC_Sensors/`** – Reading simulated analog biomedical signals (Heart Rate, SpO2, Body Temperature).

### 2. Capstone Project: Smart Realtime Patient Monitoring & Alerting System
*(In Progress)*
* **Firmware (STM32):** Continuously acquires simulated patient vitals (heart rate, SpO2, body temperature), evaluates threshold conditions, and triggers hardware/software alerts upon detecting abnormal readings.
* **PC Dashboard (Python):** Receives live telemetry over UART and visualizes patient vitals and alert statuses in real time.

---

## How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/Sangeeth626/Emertxe-Internship
   ```
2. Open **STM32CubeIDE** and set the cloned folder as your workspace.
3. Import the required project folder (`File` -> `Open Projects from File System...`).
4. Build the project (`Ctrl + B`) and load the generated `.hex` / `.elf` binary into **PICSimLab** (configured for the Nucleo-F401RE board) or flash it directly to physical hardware.
