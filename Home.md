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

'''.cpp
#include "mbed.h"
#include "rtos.h"
#include "uLCD_4DGL.h"
#include <ctime>
#include <string.h>
#include <iostream>
#include <limits.h>

// ============ METHOD DECLARATIONS  ============ 
void button_press(char bnum); 
void set_time(int hour, int minute);
void set_alarm(int hour, int minute);
void increment_hour(int &hour); 
void decrement_hour(int &hour); 
void increment_min(int &min); 
void decrement_min(int &min); 
void clear_ulcd(); 
void set_alarm_screen(); 
void set_time_screen(); 
void clock_screen(); 
void reset_alarm(); 

// ============ PIN SETUP  ============ 
DigitalOut led1(LED1);
DigitalOut led2(LED2);
DigitalOut led3(LED3);
DigitalOut led4(LED4);
DigitalOut relay(p20); 
PwmOut speaker(p21);
Serial pc(USBTX, USBRX);
Serial blue(p28,p27);
uLCD_4DGL uLCD(p9,p10,p11);// LCD Screen (tx, rx, reset)

// ============ GLOBAL VARIABLES ============ 
Mutex LCD;
volatile bool print_debug = true; 

int alarmHour = 12;
int alarmMinute = 30;
int timeHour = 12;
int timeMinute = 30;
bool colon = true; 
volatile bool time_set = false; 

enum State {
    SET_ALARM_HOUR,
    SET_ALARM_MIN, 
    SET_TIME_HOUR,
    SET_TIME_MIN,
    CLOCK
};

volatile State state= SET_TIME_HOUR;

volatile int hourTime = 0;
volatile int minuteTime = 0;
volatile int start = 0;
volatile bool alarm = 0;
volatile time_t alarm_epoch_seconds; // alarm time (in seconds since 1970)

void alarm_thread(void const *args) {
    /*
    Beep alarm with speaker PWM connected to class D amp
    */
    while(1) {
        while(alarm) {
            speaker = 0.5;
            led4 = 1; 
            Thread::wait(500); 
            led4 = 0; 
            speaker = 0.0;
            Thread::wait(500); 
        }
    }
}

void bluetooth_thread(void const *args) {
    /*
    bluetooth controller button pane
    */
    char bnum=0;
    char bhit=0;
    while(1) {
        while(!blue.readable()) Thread::yield();
        LCD.lock(); 
        char a = blue.getc(); 
        printf("\n\rbluetooth message recieved: %c", a); 
        if (a =='!') {
            char b = blue.getc();
            printf("%c", b); 
            if (b=='B') { //button data packet
                bnum = blue.getc(); //button number
                bhit = blue.getc(); //1=hit, 0=release
                printf("%c", bnum);
                printf("%c\n\r", bhit);
                if (bhit == '0') button_press(bnum);
            }
        }
        LCD.unlock(); 
        Thread::wait(50);
        led3 = !led3;
    }
}

void lcd_thread(void const *args) {
    while (1) {
        if (state == SET_ALARM_HOUR || state == SET_ALARM_MIN) {
            set_alarm_screen(); 
        } else if (state == SET_TIME_HOUR || state == SET_TIME_MIN) {
            set_time_screen();
        } else if (state == CLOCK) {
            clock_screen(); 
        }
        Thread::wait(2000);
        led2 = !led2; 
    }
}

void set_alarm_screen() {
    LCD.lock(); 
    uLCD.locate(0, 0);
    uLCD.text_width(2); //2X size text
    uLCD.text_height(2);
    uLCD.color(WHITE); 
    uLCD.printf("Set Alarm");

    uLCD.locate(4,6);
    uLCD.color(WHITE);
    uLCD.printf(":");

    // print hour 
    uLCD.locate(2,6);
    if (state == SET_ALARM_HOUR) uLCD.color(RED);
    else uLCD.color(WHITE); 
    uLCD.printf("%d", alarmHour);

    // print minute
    uLCD.locate(5,6);
    if (state == SET_ALARM_MIN) uLCD.color(RED);
    else uLCD.color(WHITE); 
    uLCD.printf("%d", alarmMinute);

    LCD.unlock(); 
}

void set_time_screen() {
    LCD.lock(); 
    uLCD.locate(0, 0);
    uLCD.text_width(2); //2X size text
    uLCD.text_height(2);
    uLCD.color(WHITE); 
    uLCD.printf("Set Time");

    uLCD.locate(4,6);
    uLCD.color(WHITE);
    uLCD.printf(":");

    // print hour 
    uLCD.locate(2,6);
    if (state == SET_TIME_HOUR) uLCD.color(RED);
    else uLCD.color(WHITE); 
    uLCD.printf("%d", timeHour);

    // print minute
    uLCD.locate(5,6);
    if (state == SET_TIME_MIN) uLCD.color(RED);
    else uLCD.color(WHITE); 
    uLCD.printf("%d", timeMinute);

    LCD.unlock(); 
}

void clock_screen() {
    time_t time_epoch_seconds; 
    time_epoch_seconds = time(NULL); // number seconds since 1970
    tm* time = localtime(&time_epoch_seconds);
    int current_minute = time->tm_min; 
    int current_hour = time->tm_hour; 
    
    LCD.lock(); 
    uLCD.locate(0, 0);
    uLCD.text_width(2); //2X size text
    uLCD.text_height(2);
    uLCD.color(WHITE); 
    uLCD.printf("Clock");

    uLCD.locate(4,6);
    if (colon) uLCD.color(WHITE);
    else uLCD.color(BLACK);
    uLCD.printf(":");

    // print hour 
    uLCD.locate(2,6);
    uLCD.color(WHITE); 
    uLCD.printf("%d", current_hour);

    // print minute
    uLCD.locate(5,6);
    uLCD.printf("%d", current_minute);

    LCD.unlock(); 
    colon = !colon; 
}

void clear_ulcd() {
    LCD.lock();
    uLCD.cls();
    LCD.unlock(); 
}

void button_press(char bnum) {
    printf("button press: %c\n\r", bnum); 
    switch(bnum) {
        case '1': // button 1 (proceed/set alarm)
            if (state == SET_TIME_HOUR) state = SET_TIME_MIN;
            else if (state == SET_TIME_MIN) {
                // printf("time set to: %i:%i\n\r", timeHour, timeMinute); 
                set_time(timeHour, timeMinute); 
                state = CLOCK;
                clear_ulcd(); 
            }
            else if (state == SET_ALARM_HOUR) state = SET_ALARM_MIN;
            else if (state == SET_ALARM_MIN) {
                // printf("alarm set to: %i:%i\n\r", alarmHour, alarmMinute); 
                set_alarm(alarmHour, alarmMinute); 
                state = CLOCK;
                clear_ulcd(); 
            }
            else if (state == CLOCK) {
                state = SET_ALARM_HOUR;
                clear_ulcd(); 
            }
            break; 
        case '2': // button 2
            alarm = 0; 
            reset_alarm(); 
            break; 
        case '3': // button 3 
            relay = 0;
            break; 
        case '7': // left arrow
            if (state == SET_TIME_HOUR) decrement_hour(timeHour); 
            if (state == SET_TIME_MIN) decrement_min(timeMinute); 
            if (state == SET_ALARM_HOUR) decrement_hour(alarmHour); 
            if (state == SET_ALARM_MIN) decrement_min(alarmMinute); 
            break; 
        case '8': // right arrow 
            if (state == SET_TIME_HOUR) increment_hour(timeHour); 
            if (state == SET_TIME_MIN) increment_min(timeMinute); 
            if (state == SET_ALARM_HOUR) increment_hour(alarmHour); 
            if (state == SET_ALARM_MIN) increment_min(alarmMinute); 
            break; 
        default: 
            break;
    }
}

void increment_hour(int &hour) {
    hour++; 
    if (hour == 25) hour = 0; 
}
void decrement_hour(int &hour) {
    hour--; 
    if (hour == -1) hour = 24; 
}
void increment_min(int &min) {
    min++; 
    if (min == 61) min = 0; 
}
void decrement_min(int &min) {
    min--; 
    if (min == -1) min = 60; 
}

void set_time(int hour, int minute) {
    /*
    set mbed internal clock given hour and minute input from user from uLCD
    no need to set the day and year, we will just make them the same for the alarm and internal clock 
    */
    struct tm current_time;
    current_time.tm_year = 2023 - 1900;
    current_time.tm_mon = 4 - 1; // month (april)
    current_time.tm_mday = 17; // day of month
    current_time.tm_hour = hour; 
    current_time.tm_min = minute; 
    current_time.tm_sec = 0;
    current_time.tm_isdst = -1; // daylight savings time flag 
    time_t t  = mktime(&current_time); // tm struct to # of seconds since 1970

    set_time(t);  // set mbed clock
    time_set = true; 
}

void set_alarm(int hour, int minute) {
    /*
    set alarm time given hour and minute input from user from uLCD
    */
    struct tm alarm_time;
    alarm_time.tm_year = 2023 - 1900;
    alarm_time.tm_mon = 4 - 1; // month (april)
    alarm_time.tm_mday = 17; // day of month
    alarm_time.tm_hour = hour; 
    alarm_time.tm_min = minute; 
    alarm_time.tm_sec = 0;
    alarm_time.tm_isdst = -1; // daylight savings time flag 
    alarm_epoch_seconds = mktime(&alarm_time); 
}

void reset_alarm() {
    alarm_epoch_seconds = INT_MAX; 
}


int main() {
    if(print_debug) printf("\n\n\rdebugging...\n\r");
    reset_alarm(); 

    Thread thread1(bluetooth_thread);
    Thread thread2(alarm_thread); 
    Thread thread3(lcd_thread); 

    time_t time_epoch_seconds; 
    
    // delay untill time set is true 
    while (!time_set) {}

    while(1) {
        // check if current time > alarm // TODO only start doing this once we set the time 
        time_epoch_seconds = time(NULL); // number seconds since 1970
        if (time_epoch_seconds > alarm_epoch_seconds) {
            alarm = 1;
            relay = 1; 
        }
        led1 = !led1; 
        Thread::wait(1000); 
    }
}
'''

