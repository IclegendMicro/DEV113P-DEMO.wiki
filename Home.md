DEV113P Point Cloud Demonstration Wiki

**Project Overview**

This repository hosts the official 3D point cloud demonstration (`DEV113P_demo_release`) for the **DEV113P** 24GHz millimetre-wave (mmWave) sensor development kit. Engineered by **ICLEGEND MICRO**, the kit utilises cascaded dual **ICL1240** SoCs (2T4R virtual array) alongside an integrated ARM Cortex-M4 MCU to deliver real-time spatial sensing—outputting 3D coordinates ($X, Y, Z$), radial velocity, and Signal-to-Noise Ratio (SNR).

For full product specifications, schematics, and SDK access, visit the [ICLEGEND MICRO Official Portal](https://www.iclegend.com/en/product/DEV113P/).

**Hardware Profile**

| Attribute | Specification |
| :--- | :--- |
| Antenna Configuration | 2T4R (Dual cascaded ICL1240 1T2R SoCs) |
| Microcontroller | ARM Cortex-M4 (up to 200 MHz) |
| Form Factor | 44 mm x 23 mm |
| Primary Applications | Indoor 3D point cloud imaging, presence detection, target tracking, gesture recognition |

**Repository Contents and Documentation**

* **`DEV113P_demo_release_20261110.zip`**: Contains the demonstration firmware binary and supporting release assets.
* **`AN10060N_DEV113P Point Cloud DEMO Description`**: The complete technical guide covering hardware wiring, serial port configuration, UART data frame protocol, and step-by-step operating instructions. **Please download and review this document directly from the repository root prior to setup.**

**Workflow Summary**

1. **Review Documentation**: Download `AN10060N` from the main repository directory to verify pinout connections and baud rate settings.
2. **Prepare Hardware**: Connect the DEV113P board to your host PC via a USB-to-UART interface.
3. **Flash and Visualise**: Extract `DEV113P_demo_release_20261110.zip` and use the **ONELAB Development Tool** to flash the firmware and render live 3D point cloud telemetry.

**Troubleshooting and Developer Notes**

* **Serial Port Connection**: If no data appears in the host tool, verify that TX/RX lines are properly cross-connected and ensure no other background terminal software is occupying the COM port.
* **USB Bridge Drivers**: Confirm that the appropriate UART bridge drivers (e.g., CH340 or CP210x, depending on your adapter) are installed and recognised by your operating system.
* **Environment Interference**: When testing indoors, large metallic surfaces near the sensor boresight may generate multipath reflections; test in an open area for baseline evaluation.
* **Issue Tracking**: For bug reports, integration questions, or feature requests, please open a discussion under the repository **Issues** tab.

Maintained by **IclegendMicro** | © ICLEGEND MICRO