# Custom PLC Design

A custom-designed PLC (Programmable Logic Controller) based on **STM32F107VCT6** (ARM Cortex-M3) microcontroller. The system features industrial-grade communication interfaces (RS232, RS485, WiFi), isolated digital I/O with optocouplers, analog signal processing, and PWM output capabilities. It's designed for industrial automation applications with high reliability and safety.

This project was designed using **Altium Designer** for schematic capture and PCB layout.

**Documentation:** [Download PDF](Picture/My_own_PLC.pdf)

## Key Features

### Communication Interfaces
- **RS232** (MAX232) - Legacy industrial device communication via UART3
- **RS485** (MAX485) - Long-distance multi-drop industrial network via UART1
- **WiFi** (ESP8266) - IoT connectivity, cloud data logging, remote control via UART2

### Digital I/O (Optically Isolated)
- **13 Digital Inputs** - PC817 optocoupler isolation for noise immunity
- **10 Digital Outputs** - PC817 + IRFZ44 MOSFET for high-power load control (solenoids, motors, relays)

### Analog I/O
- **6 Analog Inputs** (0-10V) - Voltage divider circuit for ADC protection
- **2 Analog Outputs** - DAC output for variable voltage control

### PWM Output
- **2 PWM Channels** - LM358 op-amp for signal buffering and low-pass filtering

### Power Supply
- Regulated power distribution for all subsystems

## Schematic Design

### Block Diagram
![Block Diagram](Picture/Sơ%20đồ%20khối.jpg)

### Main Schematic
![Main Schematic](Picture/Schematic_main.png)

### Analog Input
![Analog Input](Picture/A_input.png)

### Analog Output
![Analog Output](Picture/A_output.png)

### Digital Input
![Digital Input](Picture/D_input.png)

### Digital Output
![Digital Output](Picture/D_output.png)

### ESP8266 Module
![ESP8266](Picture/esp8266.png)

### Power Supply
![Power Supply](Picture/regulator.png)

## PCB Design

### 3D View
![PCB 3D View](Picture/PCB_3d.png)

### Top Layer
![Top Layer](Picture/Top_layer.png)

### GND Layer
![GND Plane](Picture/GND.png)

### PWR Layer
![Power Plane](Picture/PWR.png)

### Bottom Layer
![Bottom Layer](Picture/Bottom_layer.png)

## Bill of Materials (Main Components)

| Component | Package | Description |
|-----------|---------|-------------|
| STM32F107VCT6 | LQFP100 | Main MCU (ARM Cortex-M3) |
| ESP8266 | Module | WiFi Module |
| AMS1117 | SOT-223 | Voltage Regulator (3.3V/5V) |
| PC817 | SMD | Optocoupler (Isolation) |
| IRFZ44 | TO-220 | Power MOSFET |
| MAX232 | DIP/SOP | RS232 Transceiver |
| MAX485 | DIP/SOP | RS485 Transceiver |
| LM358 | SOP8 | Dual Op-Amp |

## License

This project is open source and available for educational and non-commercial purposes.
