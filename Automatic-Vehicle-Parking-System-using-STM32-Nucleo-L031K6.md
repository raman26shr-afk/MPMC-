## Automatic-Vehicle-Parking-System-using-STM32-Nucleo-L031K6

## Aim

To design and implement an Automatic Vehicle Parking System using STM32
Nucleo-L031K6 that detects the occupancy of parking slots, determines
the number of available spaces, and indicates when the parking area is
full.

## Components Required

-   STM32 Nucleo-L031K6
-   Two pushbuttons to simulate vehicle sensors
-   Onboard LED to indicate parking full status
-   Wokwi Simulator
-   Connecting wires
-   Serial Monitor

## Theory

An Automatic Vehicle Parking System is used to detect the availability
of parking spaces and provide information about whether parking slots
are available or occupied.

In a practical parking system, IR sensors or ultrasonic sensors can be
used to detect the presence of vehicles in individual parking slots.

In this Wokwi experiment, pushbuttons are used to simulate the vehicle
sensors.

Two parking slots are considered: - Pushbutton 1 represents the sensor
for Parking Slot 1. - Pushbutton 2 represents the sensor for Parking
Slot 2.

When a pushbutton is pressed, the STM32 changes the corresponding
parking slot status between AVAILABLE and OCCUPIED.

The STM32 calculates the number of available parking spaces. When both
parking slots are occupied, the parking area is considered FULL, and the
onboard LED is switched ON.

The parking-slot information is also displayed on the Wokwi Serial
Monitor using UART communication.

## Pin Configuration

| Component | STM32 Pin | Function |
|---|---|---|
| Slot 1 Pushbutton | PA12 | Digital Input |
| Slot 2 Pushbutton | PB0 | Digital Input |
| Parking Full LED | PB3 | Digital Output |
| USART2 TX | PA2 | Serial Data Transmission |
| USART2 RX | PA15 | Serial Data Reception |
| Pushbutton Common | GND | Ground |

## Block Diagram
