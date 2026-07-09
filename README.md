# UART Verilog Implementation

## Overview
This project implements a complete UART (Universal Asynchronous Receiver Transmitter) 
communication protocol in Verilog, simulated and verified using Vivado 2025.2.

## Modules
- **baud_gen.v** — Baud Rate Generator (divides system clock to target baud rate)
- **uart_tx.v** — Transmitter (sends 8-bit data serially with start/stop bits)
- **uart_rx.v** — Receiver (receives serial data using 16x oversampling)
- **uart_top.v** — Top module (combines all three modules)

## Specifications
- UART Frame Format: 8N1 (8 data bits, No parity, 1 stop bit)
- Baud Rate: 9600 (configurable)
- Clock Frequency: 50 MHz
- Oversampling: 16x (for reliable RX sampling)

## Simulation Results
- All modules individually tested and verified in Vivado
- Loopback test passed: TX sent 0x55, RX received 0x55 correctly

## Tools Used
- Vivado 2025.2
- Verilog HDL

## Status
Simulation complete  — Hardware testing on FPGA in progress
