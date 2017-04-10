Welcome to the ATTIX: 3D-audio-project wiki!

This wiki is a guide on how to build a device which can playback 3D audio from a Single Sound Source and Multiple Sound Sources using either a joystick or a head tracking Inertial Movement Unit (IMU).

![ATTIX](https://cloud.githubusercontent.com/assets/26575295/24842495/ea47638a-1dca-11e7-8145-e679ee787034.jpg)

![ATTIX (Top View)](https://cloud.githubusercontent.com/assets/26575295/24188121/14a6ca62-0f1b-11e7-921f-ef76ebf6783a.jpeg)
![ATTIX (Side View)](https://cloud.githubusercontent.com/assets/26575295/24188125/18f6e2d2-0f1b-11e7-8486-689c44e103b4.jpeg)

# Intro

This tutorial describes the process needed to build a 3D audio device that is portable and relatively affordable.   Applications of this device:  
* 3D Audio for Virtual Reality (VR) gaming  
* 3D Movies  
* Personal 3D Music player  
* Audio Therapy  
* Training Simulations  
* Educational Purposes  

# Materials

[Teensy 3.2](https://www.pjrc.com/store/teensy32.html)  
[Teensy Audio Adapter](https://www.pjrc.com/store/teensy3_audio.html)  
[SparkFun 9DOF Razor IMU](https://www.sparkfun.com/products/10736)  
[FTDI Breakout Board](https://www.sparkfun.com/products/9716)  
[400 mAh LiPo Battery](https://www.sparkfun.com/products/13851) 
[LiPo Battery Charger](https://www.sparkfun.com/products/11231)  
[BlueSMiRF Silver](https://www.sparkfun.com/products/12577)/ [Bluetooth Mate Silver](https://www.sparkfun.com/products/12576) x 2  
[Mini Pushbuttons](https://www.sparkfun.com/products/97) x 2  
[Latching Pushbuttons](https://www.sparkfun.com/products/11966) x 2  
[10K Potentiometer with Knob](https://www.sparkfun.com/products/9806)  
[Slide Switch](https://www.sparkfun.com/products/9609)  
[Thumb Joystick](https://www.sparkfun.com/products/9032)  
[Thumb Joystick Breakout](https://www.sparkfun.com/products/9110)  
14-pin Stackable Header x 2  
Breadboard  
Printed Circuit Board x 2  
Wires  
Headphones  
5V Power Bank  

# Methodology

1. For the head tracker, this [tutorial](https://github.com/Razor-AHRS/razor-9dof-ahrs/wiki/Tutorial) by ptrbrtz was used as a guide. Some changes to the code was done to suit the project. The head tracker used in this project is the SparkFun 9DOF Razor IMU. It was first programmed using wires, then integrated to be Bluetooth compatible.
![SparkFun 9DOF Razor IMU](https://cdn.sparkfun.com//assets/parts/4/3/8/7/10125-04b.jpg)
2. For the LiPo Battery USB charger, the [SparkFun LiPo USB Hookup Guide](https://learn.sparkfun.com/tutorials/lipo-usb-charger-hookup-guide) provides a great insight on how to begin using LiPo batteries. For this project, a 3.7V 400mAh LiPo battery was used.  
![LiPo Battery with Charger](https://cdn.sparkfun.com/assets/learn_tutorials/2/2/4/LiPo_USB_Charger_tutorial_pics-01.jpg)
3. A [Bluetooth Module Tutorial by SparkFun](https://learn.sparkfun.com/tutorials/using-the-bluesmirf/all) describe how the Bluetooth Modules are setup to communicate and link automatically. Reading the [Command Reference and User's Guide of RN-42](https://cdn.sparkfun.com/assets/1/e/e/5/d/5217b297757b7fd3748b4567.pdf) is highly recommended as it provides useful information in programming the Bluetooth modules through command mode. Bluetooth Silver Mate would be a better choice over the BlueSMiRF Silver because it fits nicely with the FTDI Breakout and Razor IMU. There will be some wiring overlap for the BlueSMiRF Silver but the problem it causes is minimal.
![BlueSMiRF Silver](https://cdn.sparkfun.com/assets/a/d/a/9/6/521783c3757b7fa1528b456a.png)  
Through the Bluetooth Command Modes, change the settings such that one of the Bluetooth modules is a master and the other is the slave. Program the master to recognize the address of the slave module.
![Bluetooth Command Modes](https://cloud.githubusercontent.com/assets/26575295/24192109/e132b1c4-0f28-11e7-8da4-df1de054805a.png)
4. Once step 1-3 is completed, integration of the Razor IMU, Bluetooth and LiPo battery can be done. A mount for the components was 3D printed out and velcro-ed to the top of the headphones to act as a wireless head tracker. The SolidWorks file for the mount used for 3D printing is in the repository.
![Head Tracker on Headphones](https://cloud.githubusercontent.com/assets/26575295/24187623/c1299c54-0f18-11e7-9ce4-562d49d32437.jpeg)
5. Assemble the components according to the Fritzing diagram on a breadboard to test if the prototype is working. The two mini push buttons act as a 'Next' and 'Previous' button. They joystick controls the positioning of the sound source. The switch enables the Bluetooth to be switched on or off. The red buttons controls between using the joystick or using the Razor IMU as the control for positioning of sound source. An additional green button is later added on to select between single or multiple sound sources.  
![Fritzing Sketch Breadboard](https://cloud.githubusercontent.com/assets/26575295/24306116/647bcd54-10fa-11e7-9765-3eec3376cbda.jpg)
Here is a picture of the breadboard in real life but missing the buttons, bluetooth and switch.
![BB IRL](https://cloud.githubusercontent.com/assets/26575295/24306363/518087c0-10fb-11e7-9ee6-749355fd33c0.png)
Once the breadboard is functioning well, transferring it onto a printed circuit board is just a matter of good soldering. Here are the schematics for the PCB layout.  
![Schematic for PCB](https://cloud.githubusercontent.com/assets/26575295/24580561/8ff664ec-173c-11e7-8064-bb365d290999.png)

Links integrating the system were created using the Teensy Audio System Design Tool for the Teensy Audio Library. Access the design tool here: https://www.pjrc.com/teensy/gui/
![Teensy Audio System Design Tool](https://cloud.githubusercontent.com/assets/26575295/24578495/e43c3cb2-1713-11e7-9dcf-2e4791869185.png)

To program the Teensy, Teensyduino software has to be installed. Teensyduino is an extension of the Arduino IDE. Learn how to install Teensyduino here: https://www.pjrc.com/teensy/teensyduino.html
![Teensyduino](https://cloud.githubusercontent.com/assets/26575295/24579714/0f87f370-172d-11e7-8891-9ef072d2dec0.jpg)