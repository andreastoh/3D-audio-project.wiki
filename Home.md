Welcome to the 3D-audio-project wiki!

This wiki is a guide on how to build a device which can playback 3D audio from a Single Sound Source and Multiple Sound Sources using either a joystick or a head tracking Inertial Movement Unit (IMU).

# Intro

This tutorial describes the process needed to build a 3D audio device that is portable and relatively affordable.   Applications of this device:  
1. 3D Audio for Virtual Reality (VR) gaming  
2. 3D Movies  
3. Personal 3D Music player
4. Audio Therapy  

# Materials

Teensy 3.2  
Teensy Audio Adapter  
SparkFun 9DOF Razor IMU  
FTDI Breakout Board  
LiPo Battery and Battery Charger  
BlueSMiRF Silver/ Bluetooth Mate Silver x 2  
Pushbuttons x 2  
Toggle Buttons x 2  
14-pin Stackable Header x 2  
10K Potentiometer  
Switch  
Joystick  
Wires  

# Methodology

1. For the head tracker, this [tutorial](https://github.com/Razor-AHRS/razor-9dof-ahrs/wiki/Tutorial) by ptrbrtz was used as a guide. Some changes to the code was done to suit the project. The head tracker used in this project is the SparkFun 9DOF Razor IMU. It was first programmed using wires, then integrated to be Bluetooth compatible.

2.
