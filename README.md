# Hi, I'm Chisom 👋

Electrical & Electronics Engineering student at **NJIT** (Albert Dorman Honors College), focused on **embedded systems and firmware**. I like writing bare-metal C, talking to peripherals over SPI/CAN/I²C, and building hardware that keeps working when things go wrong.

## 🔧 What I'm working on

- **Solid-State Flight Data Recorder ("Black Box")**: bare-metal C (no HAL) on an STM32F411RE. MPU-6500 IMU and W25Q128 NOR flash share one SPI bus, with DMA burst reads, timeout and overrun fault recovery, and a STOP-mode low-power state machine driven by Wake-on-Motion. Logs use a 256-byte page-aligned packet format with CRC-32 for power-loss recovery.
- **NJIT Robotics Club (electrical team)**: designing an ESP32-based DAQ PCB, plus sensor selection and peripherals.
- **Formula SAE NJIT (DAQ team)**: sensor selection and peripherals for the car's data acquisition system. I'm also working on an assigned side project to help improve the team's DAQ: FreeRTOS firmware that samples ADC sensor data and transmits CAN bus frames for trackside logging and diagnostics.
- **Learning**: Verilog (HDLBits).

## 🧰 Tech

![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat&logo=espressif&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=flat&logo=platformio&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-66B854?style=flat)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat&logo=raspberrypi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoColor=white)

**Firmware:** bare-metal STM32, DMA, ring buffers, ESP-IDF, FreeRTOS
**Protocols:** SPI, CAN, I²C, UART
**Hardware:** PCB design, sensor selection, DAQ

## 📌 Featured projects

| Project | Stack | Description |
|---|---|---|
| [Flight Data Recorder](https://github.com/chisome-09/REPO-NAME) | STM32F411, C, SPI, DMA | Crash-survivable IMU logger with power-loss-safe flash storage |
| [74HC595 LED Cascade](https://github.com/chisome-09/REPO-NAME) | STM32 Nucleo-F411RE, C | Bit-banged shift register driver, no HAL |

## 📫 Reach me

- LinkedIn: [Chisom Ezeanya](https://www.linkedin.com/in/ezeanya-chisom-040689380/)
- Email: cce25@njit.edu

<!-- Optional stats card. Replace chisome-09.
![Chisom's GitHub stats](https://github-readme-stats.vercel.app/api?username=chisome-09&show_icons=true&hide_border=true)
-->
