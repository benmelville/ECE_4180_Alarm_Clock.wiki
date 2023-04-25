# Alarm Clock with Lamp and LCD Screen

## Team Members
Laird Stewart, Rayan Khoury, Aman Koul, Benjamin Melville

## Link to Video: https://www.youtube.com/watch?v=4VAbUvLrLRs

![breadboard](https://github.com/benmelville/ECE_4180_Alarm_Clock/blob/main/breadboard.jpg)


# Table of Contents
1. [Project Summary](#Project-Summary)
2. [Parts List](#Parts-List)
3. [Bluetooth Controls](#controls)
4. [Schematic](#Schematic)
5. [Source Code](#Source-Code)

## Project Summary
For our ECE 4180 final project we decided to create an alarm clock that sounds an alarm and lights up a floor lamp in your room. The alarm clock will be controlled via Adafruit bluetooth app and the clock will be displayed on an LCD screen. Our implementation also uses a relay-controlled extension cord to turn on/off lamp once the alarm sounds. The entire system is designed to fit in a small packaging and sit on the floor near the power outlet the lamp is plugged in to. The user needs to set the alarm via the bluetooth app as well as set the current time. After which the alarm will sound and the lights will turn on when the clock hits the alarm time. The alarm and lights can be switched off by the user via the bluetooth app.


## Parts List
Below is a list of parts required to complete this project as well as links where you may purchase the materials. Note that wires and bread boards are not included in this list. 
* **Microcontroller**  
  * Mbed LPC1768 (https://www.sparkfun.com/products/9564)
* **Bluetooth Chip** 
  * Adafruit Bluefruit LE UART Friend (https://www.adafruit.com/product/2479)
* **LCD** 
  * uLCD-144-G2 (https://www.sparkfun.com/categories/tags/4d-systems)
* **Relay Extension Chord** 
  * PowerSwitchTail (https://www.adafruit.com/product/268)
* **Speaker** 
  * Speaker with PCB Mount (https://www.sparkfun.com/products/11089)
* **Class D Amp** 
  * SparkFun Mono Audio Amp Breakout - TPA2005D1 (https://www.sparkfun.com/products/11044)
* **5V Power Supply**
  * Wall Adapter Power Supply - 5VDC, 2A (Barrel Jack) (https://www.sparkfun.com/products/15312)
* **DC Barrel Jack Adapter**
  * DC Barrel Jack Adapter - Breadboard Compatible (https://www.sparkfun.com/products/10811)


## Bluetooth Controls

Once the mbed powers up and you are connected to the device via the BlueFruit app, then you can control the alarm clock. The first thing that will come up is a prompt for the user to set the time as seen in the screenshot below. To set the time the user presses the left and right arrows to change the hour. After the hour is set the user can press 1 to move to the minute. Just as the hour was changed the user can once again press the left and right arrow keys to change the minute. Pressing 1 again locks in the time and the clock screen is displayed. If the user would like to to set an alarm, then all they have to do is press 1 again to bring up the set alarm screen. The alarm is set by pressing the left and right arrow keys to change the hour and minute and the 1 button is used to lock in both the hour and minute (just as was done to set the time). Once the alarm is set, the user just has to wait until it is time to wake up and then the lights will come on and an alarm will sound. To turn off the alarm the user can press the 2 button and to turn off the light the user can press the 3 button. 


<img src="https://github.com/benmelville/ECE_4180_Alarm_Clock/blob/main/set_time.jpg" width="33%">
<img src="https://github.com/benmelville/ECE_4180_Alarm_Clock/blob/main/clock.jpg" width="33%">
<img src="https://github.com/benmelville/ECE_4180_Alarm_Clock/blob/main/set_alarm.jpg" width="33%">

Above you can see the three screens that are used throughout the project. 

**Note:** The text highlighted in red is the current text you are editing.

## Schematic

<img src="https://github.com/benmelville/ECE_4180_Alarm_Clock/blob/main/schematic.jpeg" width="100%">

**Note:** Vdd above is +5V. One 5V power supply can be used to power everything. The relay also has connection to wall outlet and source you are trying to power (i.e. the light you would like to turn on). We have not included these in the diagram.

## Source Code

