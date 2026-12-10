# How to Set Up Cellular for Telemetry

This document provides a simple guide to preparing the physical setup for cellular. Currently, TEL uses a Raspberry Pi + Nighthawk Hotspot configuration in order to send data over to InfluxDB. Alternatively, a method utilizing a dedicated cellular module to do this instead is being considered.

## RPI + Hotspot

1. First, we must flash TEL. In order to flash with cellular, short the two jumper wires. For radio, simply leave the jumper wires disconnected.
2. Ensure that the RPI has an SD card slotted in. The hotspot should also have an SD card (You can take off the back cover to check.)
3. Plug the hotspot and RPI into power sources and link them together with an ethernet cable. You will know that the ethernet cable is properly connected if there are lights in the port of the RPI.
4. On the hotspot under `Internet`, ensure that the `Ethernet and Cellular` is enabled. Power mode must be selected to `Performance` for ethernet to work. Reboot after making these changes by holding the power button and selecting restart.
5. Under `Network Map`, check that `sunlite` is under `Devices Connected`. This is the step where the most issues occur. You may need to adjust the ethernet settings or keep unplugging and plugging the ethernet cable back in until you see `sunlite`.
6. Connect the RPI to TEL using a USB-to-UART cable -- three of its male header wires should have the labels `GND`, `TX`, AND `RX`. Find the same labelled sockets on TEL and plug them in.
7. Now, you should be able to run the cellular scripts in `README.md` and see data on **Grafana**.

## Cellular Module - TBD
