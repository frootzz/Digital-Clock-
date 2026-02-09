# Digital Clock using Arduino Uno
An Arduino-based digital clock that shows hours, minutes, and seconds on a 16x2 LCD. Built and simulated using Tinker cad without an RTC module.

## Description
This project implements a simple digital clock using Arduino Uno and a 16×2 LCD display.  
The clock displays hours, minutes, and seconds using Arduino’s internal timing function.

## Components Used
- Arduino Uno
- 16×2 LCD Display
- Potentiometer (10kΩ) – for contrast
- Jumper Wires

## Working Principle
The Arduino uses the `millis()` function to track elapsed time.  
Every 1000 milliseconds, the seconds value is incremented.  
Minutes and hours are updated automatically when limits are reached.

## Features
- Displays time in **HH:MM:SS** format
- Uses 24-hour format
- Automatic reset after 24 hours
- LCD-based

## Language Used
Embedded C/C++ (Arduino)

## Libraries Used
- LiquidCrystal.h

## Simulation / Implementation
Designed and tested using Arduino Uno with a 16×2 LCD display  
(Simulation can be done using Tinkercad Circuits).

## Output
The LCD continuously displays the current time in hours, minutes, and seconds.

## Applications
- Digital clocks
- Embedded systems learning
- Arduino beginner projects
