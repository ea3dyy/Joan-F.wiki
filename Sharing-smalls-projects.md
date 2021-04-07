Hi this is Joan F. EA3DYY, from Vic (Barcelona). I'm a Hamradio since 16 years old and now I'm glad to share my projects in Python and other experiences with Raspbery Pi. 

Just download and fill free.

73

----//-----

## 1.- Remote swich up to 8 devices

This project allows us to turn on and off up to 8 devices through an optocoupled relays system connected to a Raspberry Pi.

![Relais](https://user-images.githubusercontent.com/82098714/113935970-7aecfd00-97f7-11eb-94fe-301e259160f6.jpg)

Software developed in Python, allows to switch each device from a small 7" screen or also remotely trough internet wih VNC.

**Small 7" screen.**

[![Everything Is AWESOME](https://img.youtube.com/vi/StTqXEQ2l-Y/0.jpg)](https://www.youtube.com/watch?v=StTqXEQ2l-Y "Everything Is AWESOME")

[![Pantalla](https://user-images.githubusercontent.com/82098714/113937494-86d9be80-97f9-11eb-804a-11d7d6bf79f4.jpg)](https://youtu.be/D0h8HM2Fopk)


![https://user-images.githubusercontent.com/82098714/113937494-86d9be80-97f9-11eb-804a-11d7d6bf79f4.jpg](https://youtu.be/D0h8HM2Fopk)

[Watch video](https://youtu.be/D0h8HM2Fopk)

Python program turns high and low level the GPIO pins to active the relais. It uses Tkinter and Canvas library to create the graphic interface.

**[Download  connexions.py file.](https://github.com/ea3dyy/Joan-F/blob/main/connexions.py) **.

In this project it is proposed to control 4 devices powered at 5V, such as Raspberry Pi or cellphones charging, and another 4 devices connected to 220V up to 10V.

The set starts from a regulated 5V and 15A of a power supply. 

**GPIO CONNECTIONS**.

* GPIO 7 switches 5V to device 1
* GPIO 11 switches 5V to device 2
* GPIO 12 switches 5V to device 3
* GPIO 13 switches 5V to device 4
* GPIO 15 switches 220V AC to device 5
* GPIO 16 switches 220V AC to device 6
* GPIO 18 switches 220V AC to device 7
* GPIO 22 switches 220V AC to device 8





