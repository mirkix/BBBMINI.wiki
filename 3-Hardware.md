# PCB
![BBBMINI](https://github.com/mirkix/BBBMINI-PCB/blob/master/picture/bbbmini.png)
---
# Schematic
[BBBMINI schematic](https://github.com/mirkix/BBBMINI-PCB/blob/master/schematic/bbbmini.pdf)
---
# Connector

## P1 & P2
* 2.54mm pin header 3 x 12 straight or 90°
* 12 x RC out 3.3V

## P3
* 2.54 mm pin header 1 x 2 straight
* Close this jumper to connect 5V BBBMINI power supply to P1 / P2 RC out 5V

## P4 
* 2.54 mm pin header 1 x 4 straight
* RC receiver input. 
* For 5V RCIN signal R4 = 1kOhm and R5 = 2kOhm.
* For 3.3V RCIN signal R4 = 0Ohm / bridged and R5 = open / not equipped.

## P5
* 2.54mm pin header female 1 x 10 straight
* MPU-9250 breakout board

## P6
* 2.54mm pin header female 1 x 7 straight
* MS5611 breakout board

## P7
* 2.54mm pin header 1 x 5 straight
* UART4 port
* RX and TV 3.3V signals

## P8
* 2.54mm pin header 2 x 23 straight
* BeagleBone connector, pin header has to soldered on the back of the BBBMINI-PCB

## P9
* 2.54mm pin header 2 x 23 straight
* BeagleBone connector, pin header has to soldered on the back of the BBBMINI-PCB

## P10
* 2.54mm pin header 1 x 5 straight
* UART5 port (GPS)
* RX and TX 3.3V signals

## P11
* 2.54mm pin header 1 x 2 straight
* Connector for power supply. Use this connector to power the BeagleBone and BBBMIN-PCB. You can also use the BeagleBone power plug to power the BeagleBone and BBBMINI-PCB.

## P12
* 2.54mm pin header 1 x 7 straight
* External SPI Bus connector for additional hardware. 
* MOSI, MISO, SCLK and CS 3.3V

## P13
* 2.54mm pin header 1 x 2 straight
* CAN Bus interface

## P14
* 2.54mm pin header 1 x 2 straight
* Close this jumper to enable 120Ohm CAN Bus resistor.

## P15
* 2.54mm pin header 1 x 5 straight
* External I2C Bus  connector for additional hardware.
* SDA and SCL 3.3V

## P16
* 2.54mm pin header 1 x 3 straight
* Additional RC_1 ESC out connector for X-Quad configuration.
* RC_1 out 3.3V

## P17
* 2.54mm pin header 1 x 3 straight
* Additional RC_3 ESC out connector for X-Quad configuration.
* RC_3 out 3.3V

## P18
* 2.54mm pin header 1 x 3 straight
* Additional RC_4 ESC out connector for X-Quad configuration.
* RC_4 out 3.3V

## P19
* 2.54mm pin header 1 x 4 straight
* Ultrasonic Range Finder connector
* Connect HC-SR04 Range Finder here.  
---
# BeagleBone
## BeagleBone Black
## Beaglebone Green
---
# RC RX
---
# IMU
## Hardware
## Dual IMU
---
# Baro
## Hardware
## Dual Baro
---
# GPS
## Hardware
## Dual GPS
---
# Display
## Hardware
You can connect a SSD1306 128x64 OLED display to the I2C port of the BBBMINI. 

Display VCC  to BBBMINI 3.3V

Display GND to BBBMINI GND

Display SCA to BBBMINI SCA

Display SCL to BBBMINI SCL

## Config
It should run out of the box, no configuration needed.
---
# Telemetry
## Ethernet / WLAN
## Radio
## Bluetooth
---
# Sonar
## Hardware
## Config
## Test
---
# Laser Rangefinder
## Hardware
## Config
## Test
---
# CAN
## Hardware
## Config