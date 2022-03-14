# Welcome to the Swalkit wiki! This page will help you build and install your SWALKIT.

***

# The SWALKIT
The design of the SWALKIT consists of three different parts: electronic design, mechanical design, and the android application.

## General overview 

The proposed solution is easy to reproduce and can be implemented by any person with minimal technical knowledge, or with the help of structures such as fablabs. Indeed, all the components of the proposed SWALKIT can be interconnected with Grove® cables and prototyping cables. The Android SWALKIT app can be used to tune the system settings. 

For a standard installation, all the software components are provided on the [repository](../tree/master/Installation). 

This wiki should help you build your own SWALKIT. You can also contribute to the project [here](https://github.com/IH2A/Swalkit/wiki/Developpers).

### Swalkit versions
We provide instructions for two versions:
* **Swalkit standard**: based on the initial prototype. Provides more functionnalities (LCD, general purpose I/O...), ideal for development. Require more soldering. 
* **Swalkit lite**: This kit was thought to be small and easy to build. It is ideal for users who only plan to build their kit without developping on it.

## Table of content
- [Welcome to the Swalkit wiki!](#welcome-to-the-swalkit-wiki-)
- [The SWALKIT](#the-swalkit)
  * [General overview](#general-overview)
  * [Table of content](#table-of-content)
  * [Electronic design](#electronic-design)
  * [Mechanical design](#mechanical-design)
    + [Printing the 3D-objects](#printing-the-3d-objects)
    + [Assembly](#assembly)
  * [Haptic feedback design](#haptic-feedback-design)
    + [Loading the program to the M5Stacks](#loading-the-program-to-the-m5stacks)
  * [Android application](#android-application)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## Electronic design

### Standard Kit

The standard kit was the first designed kit. As main component a M5Stack Core Gray powered by an ESP32 microcontroler was used as it already provides useful basic functionalities such as an LCD display and buttons to allow basic user interactions without any soldering. 

![schema_swalkit](https://user-images.githubusercontent.com/100538879/157472218-45b35b8d-03a1-429e-9b67-21b41e2a2bb2.jpg)

A power bank is used as power source and an optional switch can gives the ability to turn the system on and off without the need of disconnecting the battery. 
Moreover the system enters deep sleep mode if no activity is detected by the M5Stack Core embedded accelerometer. 
The Core communicates with the sensors using an I2C connection. 
Two I2C-Hub are used in order to communicate with several sensors.
Infrared time of flight distance sensors VL53L0X manufactured by STMicroelectronics were chosen for their high measurement accuracy despite their small footprint and low power consumption. 
The vibration motors are driven from general purpose output pins, connected through an audio amplifier. 
As such, a GF1002 Audio Amplifier Module was chosen since it is small, easy to connect and provides a potentiometer to fine tune the intensity of the vibrations.


#### Build:

To build your swalkit, you will need to purchase:
* A [M5stack gray]() with an integrated inertial unit
* A M5Stack [proto board]()
* Prototyping cables
* A high capacity powerbank (recommended: 10000 mAh for several days without charging, [link to example]())
* A USB-C cable for charging and Core programming
* An audio amplifier [GF1002]()
* Two vibration motors [LMA]() and two wires cables that goes with it
* 8 sensors [VL53L0X]() with grove connectors
* 8 [short Grove cables]() and 2 [long Grove cables]()
* 2 [smart I2C hubs]()
* Strong glue (super glue, epoxy...)
* M3 screws and bolt
* M5 screws
* 1 basic I2C hub OR 1 M5stack commu board
* (optionnal) on/off switch and a red led
* (optionnal) Cable organiser

Also you will need some tools:
* A computer (no particular requirements)
* A 3D printer
* A soldering station
* Screwdivers

##### Soldering tasks

In order to build a standard kit, you will need to solder some parts.

First the two motors, if you purchased some without cables, require to be soldered with a 1-meter long cable.
Then, get to the smart I2C hubs. If you look directly on the board, you can see that the I2C address can be selected by a smal soldering bit on the board.
Solder the first bit on one of the two hubs so that thay have differents I2C addresses.

Finally, get to the proto board. You should solder 4 cables that goes out of the proto board: 5V, GND, pin ... and pin ... .

Image proto board

Finally, wait for end of assembly before soldering the cables (from the proto board and from the motors) on the audio amplifier.

Image

(optionnal) You can add an led and switch by modifying you USB-C cable. Cut it in half, insert on the (+) the switch and the led (+ appropriate resistor), and solder cables again. If you don't want/have a switch, the other way to turn off the system is to unplug the power bank.

#### Connections

Stack your proto board to your M5Stack. Also, stack your M5stack commu board (if you have one instead of the basic I2C hub).
Assemble your M5Stack and amplifier in the central unit box (see mechanical design below) using screws and glue.
Assemble your sensors in the sensor boxes (again see mechanical design below), along side the smart I2C hubs.
If you have the commu board: Two grove cables goes out of the commu board toward the two sensor case. If you have a basic I2C hub, a short grove cable goes between the mstack and the basic hub, and then two cables goes toward the two sensor cases. In each case, you can connect the long grove c ables to the smart I2C hub of each box.
Then, connect a small grove cable between the hub and the 4 sensors, for each box.

Finally, connect the power bank to the M5stack using the USB-C cable. There should be enough place in the central unit box to store your power bank in it. We recommend you use velcro to fix it during usage, and for easy removal during charge.


### Lite kit

To build the lite kit, you will need to purchase:
* An M5atom + motor controller bundle. We will call it master.
* An M5atom + sd card reader bundle. We will call it slave.
* (optionnal) An M5atom with led matrix to replace the master M5atom (Led are used to display sensors info for debug purpose)
* Powerbank (select 1 of the two suggestions)
   + 2 powerbanks (recommended: 2000 mAh for slave, 10000 mAh for master, for several days without charging, [link to example]())
   + 1 high capacity powerbank with 2 usb outputs (10000 mAh)
* 2 USB-C cables for charging and Core programming (short ones should do it)
* Two vibration motors [LMA]() and two wires cables
* 8 sensors [VL53L0X]() with grove connectors
* 8 [short Grove cables]() and 2 [long Grove cables]()
* 2 [smart I2C hubs]()
* Strong glue (super glue, epoxy...)
* 1 basic I2C hub
* (optionnal) Cable organiser
* (optionnal) Phones armbands (instead of 3D printed central unit box)

Also you will need some tools:
* A computer (no particular requirements)
* A 3D printer
* A soldering station
* Screwdivers

##### Soldering tasks

Get to the smart I2C hubs. If you look directly on the board, you can see that the I2C address can be selected by a smal soldering bit on the board.
Solder the first bit on one of the two hubs so that thay have differents I2C addresses.

#### Assembly

Glue the slave to its powerbank. Plug its sd card in the dedicated module.

Glue the master on its power bank. Connect the motors to the domino on the motor controller module. Glue the basic I2C hub to the master powerbank.

Connect a short grove cable between the master and the basic I2C hub.
Assemble your sensors in the sensor boxes (again see mechanical design below), along side the smart I2C hubs.
In each box, you can connect 2 long grove cables from the basic I2C hub to the smart I2C hub of each box.
Then, connect a small grove cable between the hub and the 4 sensors, for each box.

Finally, put the master and slave in the central unit box OR in a phone armband and fix it to your walker.

## Mechanical design

The system housings are 3D-printed with flexible fit so that they can be adapted to other walker model form factors.
The mechanical designs are based on the measurements of a GEMINO walker. 
3D printing models are provided to ensure quick and cost-effective reproduction of the housings by any 3D-printer.

### Printing the 3D-objects
For the Smart Walker you will need to print the following parts:
Sensor Case - Body (2 x mirrored)
	Sensor Case - Top (2 x mirrored)
Sensor Case – Support (2 x mirrored)
	Motor Case (2 x mirrored) 
	Motor Case Top
For the wheelchair you will need to print the following parts:
Sensor Case Big – Body	
	Sensor Case Big – Top	
Motor Case Big 1 (2 x mirrored) 
Motor Case Big 2 (2 x mirrored) 
	Motor Case Top
	Tablet M5 (has to be mirrored for left-handers)

### Assembly
The sensors have to be positioned in the sensor cases and fixed with M2 screws. Then the sensors are going to be connected with the I2C Hub following the scheme:

Note, that for the walker you will have to change the address of one of the hubs by soldering the following connection:

Then the lid can be screwed to the bottom to close the case.
The motors will be glued inside their cases, then the cases can be screwed to the walker.

For the wheelchair the tablet will be screwed to the armrest (on the left for right-handers and on the right for left-handers). The M5Stack can be glued to the tablet. If you wish to install the LED strip as well cut it to a length of 5 LEDs and glue them on the curve of the tablet. The gab on the inner side of the tablet is meant for the H-Bridge.

Next you will have to connect everything with cables.


## Haptic feedback design
We chose haptic feedback over the use of audio feedback as it requires less cognitive load \cite{kerdegari2016head}\cite{martinez2014cognitive}. In fact, audio feedback is not a sustainable form of feedback as it is not applicable in a noisy environment and it can overload the cognitive capacities because the user has to distinguish the sound feedback of the device and the other sounds (solicitations from other people, ambient sound, etc).
We used Linear Resonant Actuator (LRA) from foster to generate haptic feedback.
Frequencies and patterns can be configured thanks to an Android smartphone application. We continued the user-centered approach throughout the design process by regularly testing successive prototypes with end-users. 

The M5Stack Core code has two main tasks: reading and interpreting the sensor values to provide the feedback and enabling a Bluetooth connection with the App to modify the system settings. The sensor values are constantly read by the system.% and stored in a vector.
Based on these values and given thresholds saved on an SD-card, feedback is provided in the form of different vibration frequencies and pulsing. Four critical distance thresholds are stored in each profile: far, near and danger on each side as well as a critical threshold for frontal danger. Once the sensor measurements fall below one of these critical values the corresponding frequency and pulse length are activated indicating the rough distance and direction on the obstacle. In the case of a frontal danger the frontal settings are prioritised to make both sides vibrate. In any other case the side closer to the obstacle vibrates.
To keep a low power consumption, the accelerometer embedded in the M5stack Core is used to detect inactivity. In this case,  haptic feedback is switched off and the M5Stack Core enters deep sleep.

[**Building instructions**](https://github.com/IH2A/Swalkit/wiki/Feedback)

### Loading the program to the M5Stacks
For loading a program to the M5Stacks you will need a corresponding program like the ESP Flash Tools from Espressif or Visual Studio Code. 
The second option is only necessary if you want to change the code. You will find the ESP Flash Tools here: Tools | Espressif Systems. Download the Flash Download Tools. You will download a Zip file containing an exe-file: flash_download_tool_x where x is the version number. Double-click this file to execute it and install your program. A window will open. Select ESP32 as chipType and develop as workMode. With the “…”-button you can choose the program you want to load on your M5Stack. Change the COM-Port according to your device…
To install Visual Studio Code go to https://code.visualstudio.com/download and chose the version according to your computer. Download and execute. Next you will need PlatformIO, you will find the download files here: PlatformIO IDE - Visual Studio Marketplace. Once set up you can open VSCode. Click on “File” and “open Folder…” to select the program folder for the M5Stack from your file system. Now you can plug in your M5Stack. In VSCode you will find a button that shows a flash and says “PlatformIO: Upload” when you hover over it. Click on it to program your device.
## Android application
An intuitive and easy to use Android application allows the user to overview and change the settings of profiles saved on the M5Stack core. In the application several profiles can be stored to make switching to a new profile fast and easy. A table provides an overview over critical distance thresholds as well as their corresponding frequencies and pulses and allows to modify them. Additionally the application displays a diagram illustrating the current sensor values to simplify diagnoses in the case of malfunctioning. Three languages are available : English, French and German.

[**Building instructions**](https://github.com/IH2A/Swalkit/wiki/App)



To install the application on your device you will need the APK-file. Download the file in a folder on your device and try to open it. Click on install, the application will be available on the device. For some devices it might be necessary to allow the installation of APKs from unknown sources. If problems occur in this step please check that for your specific device.

[Installation of app](Installation/App/README.md)

Before the first connection you have to couple your devices:
	- turn on Bluetooth on your device
	- press Button A on your M5Stack to start Bluetooth
- Your Android device should find a Bluetooth device “Fauteuil IRISA”, chose it for connecting and wait for the coupling process to finish
For every connection to your M5 do the following:
	- turn on Bluetooth on your Android device
	- turn on Bluetooth on your M5Stack by pressing Button A
- open the Application and choose your M5Stack from the device list, after a few seconds you should connect automatically
Once connected you will start on the profile page showing you your current profile. If you already have profiles saved on your Android device you can simply change devices with the corresponding button
--bild
By changing the name of the profile and hitting safe profile you will create a new profile that is going to be saved on your android device.
Swipe to access the profile settings. You will find a table containing the following settings:
Frequency: the vibration frequency for a critical distance value
Pulse: the pulse length for a critical distance value
Distance: the critical distance values
These settings can be changed for 4 danger levels:
Front: an obstacle is detected on front of the walker/ right behind the wheelchair. It is recommended to set this value higher than the others to detect frontal obstacles earlier.
Danger; Near; Far: Three distance levels for lateral obstacles.
For all cases vibration and pulses can be turned off.
The M5Stack can hold two profiles at once. To change between the profiles you have to press Button C. You can change the profile every time, also when connected to your Android device to change the second profile respectively.
If you swipe further you will have an overview of the current sensor data. This diagram can help to find malfunctioning sensors.
Troubleshooting:
If you cannot find your M5Stack in the device list make sure both sides have Bluetooth turned on and that your Android device already knows your M5Stack (see first connection). You will know the Bluetooth on the M5Stack is turned on because a blue “B”-sign will appear.
If you have already connected to another “Fauteuil IRISA”-device and now can’t connect, erase the old device from your Bluetooth list before restarting with the steps for a first connection.
