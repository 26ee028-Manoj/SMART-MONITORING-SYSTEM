# Smart Energy Guardian

### Hardware Setup and Project Report

## 1. Project Overview

**Smart Energy Guardian** is an ESP32-based energy-monitoring and
motion-detection prototype. It is designed to monitor current on two
separate electrical lines, detect movement using a PIR sensor, and
control an indicator LED. Sensor readings can be sent over Wi-Fi to a
laptop-based web application for monitoring.

The project aims to make energy usage easier to observe and encourage
more efficient use of electrical appliances.

## 2. Objectives

-   Monitor current on two separate lines using ACS712 current sensors.
-   Detect movement using a PIR motion sensor.
-   Control a 5V indicator LED through the ESP32.
-   Collect sensor readings using an ESP32 development board.
-   Send readings to a web dashboard for monitoring and alerts.
-   Demonstrate the use of embedded systems and IoT in energy
    monitoring.

## 3. Hardware Components

  ------------------------------------------------------------------------
  Component                                 Quantity Purpose
  --------------------- ---------------------------- ---------------------
  ESP32 development                                1 Main controller and
  board                                              Wi-Fi communication

  ACS712 30A current                               2 Current measurement
  sensor module                                      for two lines

  PIR motion sensor                                1 Motion detection
  module                                             

  5V LED                                           1 Visual indication

  Breadboard                                       1 Prototype circuit
                                                     assembly

  Jumper wires                           As required Low-voltage
                                                     connections

  USB cable                                        1 ESP32 power and
                                                     programming
  ------------------------------------------------------------------------

## 4. Pin Connection Reference

The following pin assignments are shown in the hardware diagram.

  -----------------------------------------------------------------------
  Module                  Module pin              ESP32 connection
  ----------------------- ----------------------- -----------------------
  ACS712 -- Line 1        VCC                     5V / VIN supply, as
                                                  supported by the board
                                                  and module

  ACS712 -- Line 1        OUT                     GPIO 34

  ACS712 -- Line 1        GND                     GND

  ACS712 -- Line 2        VCC                     5V / VIN supply, as
                                                  supported by the board
                                                  and module

  ACS712 -- Line 2        OUT                     GPIO 35

  ACS712 -- Line 2        GND                     GND

  PIR sensor              VCC                     5V supply, if supported
                                                  by the sensor module

  PIR sensor              OUT                     GPIO 27

  PIR sensor              GND                     GND

  LED                     Anode (+)               5V supply through a
                                                  suitable
                                                  current-limiting
                                                  resistor and driver
                                                  circuit

  LED                     Cathode (−)             Suitable driver circuit
                                                  controlled by GPIO 26
  -----------------------------------------------------------------------

**Important electrical note:** ESP32 GPIO pins are not 5V tolerant. Do
not connect a 5V signal directly to an ESP32 input. Confirm the ACS712
module's output range and use a suitable signal-conditioning circuit so
the voltage at GPIO 34 and GPIO 35 remains within the ESP32 ADC input
limits. The LED must have a current-limiting resistor and an appropriate
driver; do not connect it directly between 5V and a GPIO pin.

## 5. Working Principle

### 5.1 Current Monitoring

Each ACS712 module senses current on its respective line and produces an
analogue output voltage. The ESP32 reads the sensor outputs through GPIO
34 and GPIO 35. The readings can then be processed by the program to
estimate the current in each line.

The two channels allow the system to monitor two loads independently.
Accurate measurements require correct sensor calibration and suitable
signal conditioning.

### 5.2 Motion Detection

The PIR sensor detects changes in infrared energy caused by movement in
its field of view. Its digital output is connected to GPIO 27. The ESP32
reads this signal and can use it to trigger a motion status or an alert
in the monitoring application.

### 5.3 LED Indication

The LED acts as a visual status indicator. The ESP32 controls it through
a suitable driver circuit associated with GPIO 26. The program can
switch the indicator according to the project's selected status or alert
conditions.

### 5.4 Wi-Fi Monitoring

The ESP32 can connect to a Wi-Fi network and transmit processed sensor
data to a laptop web application. The dashboard can display the two
current channels and motion status. The communication method and data
format must match the web application's implementation.

## 6. System Block Diagram

``` text
       ACS712 – Line 1 ──> GPIO 34 ──┐
                                     │
       ACS712 – Line 2 ──> GPIO 35 ──┤
                                     │
       PIR Sensor ───────> GPIO 27 ──┤
                                     ▼
                               ESP32 Board
                                     │
                          ┌──────────┴──────────┐
                          │                     │
                     LED Driver             Wi-Fi
                          │                     │
                     5V LED              Laptop Web App
                                                │
                                      Live Monitoring
```

## 7. Software Requirements

-   Arduino IDE or another ESP32-compatible development environment.
-   ESP32 board support package.
-   Wi-Fi credentials for the network used by the prototype.
-   A web application or server that accepts data from the ESP32.
-   Firmware implementing sensor acquisition, calibration, motion
    detection, LED control, and network communication.

## 8. Applications

-   Demonstration of two-channel current monitoring.
-   Basic IoT-based energy monitoring.
-   Motion detection and status indication.
-   Educational projects involving ESP32, sensors, and web dashboards.
-   A foundation for developing energy-awareness and alert systems.

## 9. Safety and Technical Considerations

-   **Do not assemble, modify, or test mains-voltage wiring as a student
    prototype without a qualified supervisor.** Mains circuits can cause
    fatal electric shock and fire.
-   Keep the ESP32, breadboard, and all low-voltage electronics isolated
    from exposed mains conductors.
-   Use properly rated, enclosed current-sensing hardware and have any
    mains-side installation completed and checked by a qualified
    electrician.
-   Never place a bare breadboard or loose jumper wires in a
    mains-current path.
-   Check the ACS712 module's output voltage range before connecting it
    to an ESP32 ADC input. Add appropriate signal conditioning where
    required.
-   Use a current-limiting resistor and suitable driver for the LED.
-   Verify the sensor model, calibration, supply requirements, and
    pinout before powering the circuit.
-   Treat readings from an uncalibrated prototype as estimates, not
    certified electrical measurements.

## 10. Expected Outcome

When correctly assembled and calibrated, the prototype is expected to:

1.  Read current-sensor signals from two independent channels.
2.  Detect motion through the PIR sensor.
3.  Control a visual indicator through a suitable driver.
4.  Send the collected data to a compatible web application over Wi-Fi.
5.  Present the monitored information for demonstration and analysis.

## 11. Conclusion

Smart Energy Guardian demonstrates how an ESP32 can combine current
sensing, motion detection, indicator control, and Wi-Fi communication in
one IoT prototype. By monitoring two current channels and reporting
motion status to a web dashboard, the project provides a practical
learning example of embedded systems and energy-monitoring concepts.
Further development can improve measurement accuracy, dashboard
features, alert handling, and electrical protection.

------------------------------------------------------------------------

**Project:** Smart Energy Guardian\
**Controller:** ESP32\
**Sensors:** 2 × ACS712 current sensor modules, 1 × PIR motion sensor\
**Output:** 5V indicator LED and Wi-Fi web dashboard
