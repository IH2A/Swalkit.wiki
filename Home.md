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
* **Swalkit standard**: based on the initial prototype. Provides more functionnalities (LCD, general purpose I/O...), ideal for development. Requires more soldering. 
* **Swalkit lite**: This kit was thought to be small and easy to build. It is ideal for users who only plan to build their kit without developping on it.

## Table of content
- [Welcome to the Swalkit wiki! This page will help you build and install your SWALKIT.](#welcome-to-the-swalkit-wiki--this-page-will-help-you-build-and-install-your-swalkit)
- [The SWALKIT](#the-swalkit)
  * [General overview](#general-overview)
    + [Swalkit versions](#swalkit-versions)
  * [Table of content](#table-of-content)
  * [Electronic design](#electronic-design)
    + [Standard Kit](#standard-kit)
    + [Lite kit](#lite-kit)
  * [Mechanical design](#mechanical-design)
    + [Printing the 3D-objects](#printing-the-3d-objects)
    + [Assembly](#assembly-1)
  * [Haptic feedback design](#haptic-feedback-design)
    + [Loading the program to the M5Stacks](#loading-the-program-to-the-m5stacks)
  * [Android application](#android-application)




## Electronic design

### Standard Kit

The standard kit was the first designed kit. As main component an M5Stack Core Gray powered by an ESP32 microcontroler was used as it already provides useful basic functionalities such as an LCD display and buttons to allow basic user interactions without any soldering. 

A power bank is used as power source and an optional switch gives the possibility to turn the system on and off without the disconnecting the battery. 
Moreover the system enters deep sleep mode if no activity is detected by accelerometer  embedded in the M5Stack Core. 
The Core communicates with the sensors using an I2C connection. 
Two I2C-Hubs are used in order to communicate with several sensors.
VL53L0X Infrared time of flight distance sensors manufactured by STMicroelectronics were chosen for their high measurement accuracy despite their small footprint and low power consumption.
The vibration motors are driven from general purpose output pins, connected through an audio amplifier. 
As such, a GF1002 Audio Amplifier Module was chosen since it is small, easy to connect and provides a potentiometer to tune the intensity of the vibrations.

![schema_swalkit](https://user-images.githubusercontent.com/100538879/157472218-45b35b8d-03a1-429e-9b67-21b41e2a2bb2.jpg)


#### Build:

To build your swalkit, you will need to purchase:
* An [M5stack gray](https://www.gotronic.fr/art-kit-de-developpement-m5-gray-k002-27882.htm) with an integrated inertial unit
* A micro SD card (1go)
* An M5Stack [proto board](https://www.gotronic.fr/art-module-de-prototypage-m001-27887.htm)
* Prototyping cables
* A high capacity powerbank (recommended: 10000 mAh for several days without charging, [link to example](https://www.gotronic.fr/art-batterie-externe-usb-upbk10002bk-32824.htm))
* A USB-C cable for charging and Core programming
* An audio amplifier [GF1002](https://www.amazon.fr/vs-elec-PAM8403-potentiom%C3%A8tre-amplificateur-num%C3%A9rique/dp/B07PMY9R9B)
* Two vibration motors [LMA](https://www.foster-electric.com/products/vibration_actuator/) and two wire cables that go with it, or [ramble motors](https://www.cdiscount.com/jeux-pc-video-console/xbox-one/moteur-de-vibration-piece-de-rechange-pour-le-cont/f-1030201-mag0755365031755.html?idOffre=1771566349&cid=search_pla&cm_mmc=PLA!COR!!MP!14998030949!m312130142_pMAG0755365031755-1771566349_l9055381_tpla-438932949502_&gclid=CjwKCAjwlcaRBhBYEiwAK341jaSZADGtmtDQwTCBrzwd-OtNvVs3FEVTKp1Nu48vzUmzsETf6WRishoCD7kQAvD_BwE), however, they might be tricky to configure as they are not very responssive, in particular when using pulses patterns.
* 8 sensors [VL53L0X](https://www.gotronic.fr/art-module-grove-time-of-flight-101020532-28252.htm) with grove connectors
* 8 [short Grove cables](https://www.gotronic.fr/art-lot-de-5-cables-grove-5-cm-19055.htm) and 2 [long Grove cables](https://www.gotronic.fr/art-lot-de-5-cables-grove-50-cm-22297.htm) (the sensors might come with cables but they do not have the right length)
* 2 [smart I2C hubs](https://www.gotronic.fr/art-hub-8-ports-i2c-grove-103020293-31770.htm)
* Strong glue (super glue, epoxy...)
* M3 and M2 screws and bolts
* M5 screws for M5stack
* 1 [basic I2C hub](https://www.gotronic.fr/art-hub-4-ports-i2c-grove-103020006-19033.htm) OR 1 [M5stack commu board](https://www.gotronic.fr/art-module-can-et-rs485-m011-29233.htm).
* (optionnal) on/off switch and a red led
* (optionnal) Cable organiser

Also you will need some tools:
* A computer (no particular requirements)
* A 3D printer
* A soldering station
* Screwdriver

##### Soldering tasks

In order to build a standard kit, you will need to solder some parts.

In case you purchased motors without cables or very short ones you will have to solder a cable of the length of 1m on each of them.
Then, get to the smart I2C hubs. If you look on the board you can see that the I2C address can be selected by a smal soldering connection on the board. Solder the first two bits (A0 and A1) on the one of the two hubs that will go on the right. This makes sure your two Hubs have different addresses.

<p align="center"> <img src="https://user-images.githubusercontent.com/100538879/158396947-d8efacd1-f917-4ef9-980c-280def52756b.jpg" alt="img1" height="400"/> 

Finally, get to the proto board. You should solder 4 cables that goes out of the proto board: 5V, GND, pin 16 and pin 17.

Image proto board

At the end of assembly you will be soldering the cables (from the proto board and from the motors) to the audio amplifier.

Image

(optionnal) You can add an led and a switch by modifying you USB-C cable. Cut it in half, insert on the (+) the switch and the led (+ appropriate resistor), and solder cables again to reconnect them. If you don't want/have a switch, turn off the swstem by unplugging the power bank.

#### Connections

Stack your proto board to your M5Stack. Also, stack your M5stack commu board (if you have one instead of the basic I2C hub).
Assemble your M5Stack and amplifier in the central unit box (see mechanical design below) using screws and glue.
Assemble your sensors in the sensor boxes (again see mechanical design below), along side the smart I2C hubs.
If you have the commu board: Two grove cables go out of the commu board towards the two sensor cases. If you have a basic I2C hub, a short grove cable goes between the mstack and the basic hub and then two cables go towards the two sensor cases. In each case, you can connect the long grove cables to the smart I2C hub of each box.
Then, connect a small grove cable between the hub and the 4 sensors of each box.

<p align="center"> <img src="https://user-images.githubusercontent.com/100538879/158400182-8fecf1f1-94f8-4b1c-8215-f870560605ab.jpg" alt="img1" height="400"/> 
<p align="center"> <img src="https://user-images.githubusercontent.com/100538879/158399697-08c1fc10-4785-4719-badf-0f2f6a9c3778.png" alt="connect" height="400"/>


Finally, connect the power bank to the M5stack using the USB-C cable. There should be enough space in the central unit box to store your power bank in it. We recommend you use velcro to fix it during usage, and for easy removal during charge.


### Lite kit

To build the lite kit, you will need to purchase:
* A [M5atom + motor controller bundle](https://www.gotronic.fr/art-kit-atom-rs485-k045-32911.htm).
* [An M5atom with led matrix](https://www.gotronic.fr/art-module-atom-matrix-c008-b-32197.htm) as it embed a IMU and gives feedback for configuration.
  + there is a possibility to use an external IMU and keep the standard M5atome that goes in the motor bundle (not supported in the code yet).
* Powerbank (select 1 of the two suggestions)
   + 1 small Powerbank (for the M5atom) and a rechargable battery pack (for the motors)
   + 1 [smart powerbank (power delivery)](https://fr.rs-online.com/web/p/batteries-externes/2019782) with [PD enable module](https://www.conrad.fr/p/joy-it-com-zy12pdn-st-convertisseur-1-pcs-2475889)
* A USB-C cable for charging and Core programming
* An audio amplifier [GF1002](https://www.amazon.fr/vs-elec-PAM8403-potentiom%C3%A8tre-amplificateur-num%C3%A9rique/dp/B07PMY9R9B)
* Two vibration motors [LMA](https://www.foster-electric.com/products/vibration_actuator/) and two wire cables that go with it, or [ramble motors](https://www.cdiscount.com/jeux-pc-video-console/xbox-one/moteur-de-vibration-piece-de-rechange-pour-le-cont/f-1030201-mag0755365031755.html?idOffre=1771566349&cid=search_pla&cm_mmc=PLA!COR!!MP!14998030949!m312130142_pMAG0755365031755-1771566349_l9055381_tpla-438932949502_&gclid=CjwKCAjwlcaRBhBYEiwAK341jaSZADGtmtDQwTCBrzwd-OtNvVs3FEVTKp1Nu48vzUmzsETf6WRishoCD7kQAvD_BwE), however, they might be tricky to configure as they are not very responssive, in particular when using pulses patterns.
* 8 sensors [VL53L0X](https://www.gotronic.fr/art-module-grove-time-of-flight-101020532-28252.htm) with grove connectors
* 8 [short Grove cables](https://www.gotronic.fr/art-lot-de-5-cables-grove-5-cm-19055.htm) and 2 [long Grove cables](https://www.gotronic.fr/art-lot-de-5-cables-grove-50-cm-22297.htm) (the sensors might come with cables but they do not have the right length)
* 2 [smart I2C hubs](https://www.gotronic.fr/art-hub-8-ports-i2c-grove-103020293-31770.htm)
* Strong glue (super glue, epoxy...)
* M3 and M2 screws and bolts
* 1 [basic I2C hub](https://www.gotronic.fr/art-hub-4-ports-i2c-grove-103020006-19033.htm)
* (optionnal) Cable organiser
* (optionnal) Phones armband (instead of 3D printed central unit box)

Also you will need some tools:
* A computer (no particular requirements)
* A 3D printer
* A soldering station
* Screwdrivers

##### Soldering tasks

(Similar to standard kit, without the proto board)
First the two motors, if you purchased some without cables, require to be soldered with a 1-meter long cable.
Then, get to the smart I2C hubs. If you look directly on the board, you can see that the I2C address can be selected by a smal soldering bit on the board.
Solder the first bits (A0 and A1) on the one of the two hubs that goes on the right so that thay have differents I2C addresses.

#### Assembly

Connect the motors to the domino on the motor controller module. Each motor will be connected to one of Out1 or Out2 respectively and to VIN. The battery pack will be connected to VIN and GND. Connect a short grove cable between the M5atom and the basic I2C hub.
Assemble your sensors in the sensor boxes (again see mechanical design below), along side the smart I2C hubs.
In each box, you can connect 2 long grove cables from the basic I2C hub to the smart I2C hub of each box.
Then, connect a small grove cable between the hub and the 4 sensors, for each box (same as standard kit). The sensors will be connected to the first four connectors of the hub (I2C0 to I2C3)

Finally, put the M5atom, the i2c hub and the powerbank in the central unit box OR in a phone armband and fix it to your walker.

## Mechanical design

The system housings are 3D-printed with flexible fit so that they can be adapted to other walker model form factors.
The mechanical designs are based on the measurements of a GEMINO walker. 
3D printing models are provided to ensure quick and cost-effective reproduction of the housings by any 3D-printer.
3D models are available [here](../tree/master/Installation/3D print).

### Printing the 3D-objects

For the Smart Walker you will need to print the following parts:
* Motors:
 + 1 left motor case
 + 1 right motor case
 + 2 motor caps
* central unit:
 + 1 Top
 + 1 Bottom
* sensor cases:
 + 1 bottom left
 + 1 bottom right
 + 1 left support
 + 1 right support
 + 1 left top
 + 1 right top

![1647353668951](https://user-images.githubusercontent.com/100538879/158404847-d60e4cb2-277c-4f2b-8065-4e2ad73fefac.jpg)

### Assembly
The sensors have to be positioned in the sensor cases and fixed with M2 screws.
Connections are explained in the electronic design section. 
Once everything is properly connected, the lid can be screwed to the bottom to close the case.

![IMG_20220315_150731](https://user-images.githubusercontent.com/100538879/158404957-032978ae-8c16-4b47-b6ed-7f1bbf5252b5.jpg)

The motors will be glued inside their cases, then the cases can be screwed to the walker. Glue between the walker and the motor cases provides a better transfer of the vibrations.

![IMG_20220315_150659](https://user-images.githubusercontent.com/100538879/158405085-b02cc547-043b-4e4f-adda-51c2e7638466.jpg)
![IMG_20220315_150711](https://user-images.githubusercontent.com/100538879/158405089-6fcba86b-6bc6-4005-a61a-a09dbc90a2e9.jpg)


The sensors suport can be glued to the walker, you can also use additionnal zip ties.
![1647353668916](https://user-images.githubusercontent.com/100538879/158405127-925f78c5-8c94-402b-8e17-a0fb7030fa93.jpg)

Finally, the sensor boxes can be glued on the supports. The second sensor should face the frontal direction.

![IMG_20220315_150724](https://user-images.githubusercontent.com/100538879/158404953-f6c5ed97-290f-4102-9b4a-4a24b091e6be.jpg)

## Haptic feedback design

We chose haptic feedback over the use of audio feedback as it requires less cognitive load.
In fact, audio feedback is not a sustainable form of feedback as it is not applicable in a noisy environment and it can overload the cognitive capacities because the user has to distinguish the sound feedback of the device and the other sounds (solicitations from other people, ambient sound, etc).
We used Linear Resonant Actuators (LRA) from foster to generate haptic feedback. However, fell free to try other motors such as vibrating motors for gaming controller. Such motors are less responssive, so you might have trouble with frequency and pattern différentiation.
Frequencies and patterns can be configured thanks to an Android smartphone application. We continued the user-centered approach throughout the design process by regularly testing successive prototypes with end-users. 

The M5Stack Core/M5atom code has two main tasks: reading and interpreting the sensor values to provide the feedback and enabling a Bluetooth connection with the App to modify the system settings. The sensor values are constantly read by the system.
Based on these values and given thresholds saved on an SD-card, feedback is provided in the form of different vibration frequencies and pulsing. Four critical distance thresholds are stored in each profile: far, near and danger on each side as well as a critical threshold for frontal danger. Once the sensor measurements fall below one of these critical values the corresponding frequency and pulse length are activated, indicating the rough distance and direction of the obstacle. In the case of a frontal danger the frontal settings are prioritised to make both sides vibrate. In any other case only the side closer to the obstacle vibrates.
To keep a low power consumption, the accelerometer embedded in the M5stack Core is used to detect inactivity. In this case,  haptic feedback is switched off and the M5Stack Core enters deep sleep.


### Loading the program to the M5Stacks

#### Using the installer

You can use the installation tool in the Installation folder [here](../tree/master/Installation/M5Stack%20flash).
Double-click on the executable file to execute it and install your program on the M5stack (or M5atom). 
A window will open. Select "ESP32" as chipType and "develope" as workMode. 

With the “…”-button you can choose the program you want to load on your M5Stack. Change the COM-Port according to your device. You can check your COM-Port bu unplugging and replugging your device, you should see the related Port dissappear and appear again in the COM-Port list.

Select the binary file by clicking on the 3 dots button on the first line. Write the address 0x0 on the right. Activate the file by clicking on the checklbox on the left.

![Annotation 2022-03-15 114700](https://user-images.githubusercontent.com/100538879/158423928-a8062d9d-0a3e-41e8-85c9-66f8889a7d14.jpg)

Click on "Start" to upload the program.

If you are familiar with vscode and the vscode extension platformio, you can use the pio project in the developpement folder and upload your program through platformio.

## Android application
An intuitive and easy to use Android application allows the user to overview and change the settings of profiles saved on the M5Stack core. In the application several profiles can be stored to make switching to a new profile fast and easy. A table provides an overview over critical distance thresholds as well as their corresponding frequencies and pulses and allows to modify them. Additionally the application displays a diagram illustrating the current sensor values to simplify diagnostics in the case of malfunctioning. Three languages are available : English, French and German.

<p float="left">
  <img src="https://user-images.githubusercontent.com/100538879/158563967-85939360-8a97-4de9-afbc-358f93a8b0bb.png" height="600" />
  <img src="https://user-images.githubusercontent.com/100538879/158563972-ee6c13e9-8fd0-4255-a195-b057f94d6434.png" height="600" /> 
  <img src="https://user-images.githubusercontent.com/100538879/158563973-f23d34f2-b4dd-41b2-8a14-72410c71b063.png" height="600" />
</p>

To install the application on your device you will need the APK-file available [here](../tree/master/Installation/App). Download the file in a folder on your device and try to open it. Click on install, the application will be available on the device. For some devices it might be necessary to allow the installation of APKs from unknown sources. If problems occur in this step please check that for your specific device.

Before the first connection you have to couple your devices:
* turn on Bluetooth on your device
* press Button A on your M5Stack to start Bluetooth

Your Android device should find a Bluetooth device “Fauteuil IRISA”, chose it for connecting and wait for the coupling process to finish
For every connection to your M5 do the following:
* turn on Bluetooth on your Android device
* turn on Bluetooth on your M5Stack by pressing Button A. Sometimes the buttons might not react correctly. You will know you entered Bluetooth mode when a blue B appears on the screen
* open the Application and choose your M5Stack from the device list, after a few seconds you should connect automatically

Once connected you will start on the profile page showing you your current profile. If you already have profiles saved on your Android device you can simply change devices with the corresponding button

By changeing the name of the profile and hitting "safe profile" you will create a new profile that is going to be saved on your android device.
Swipe to access the profile settings. You will find a table containing the following settings:
* Frequency: the vibration frequency for a critical distance value
* Pulse: the pulse length for a critical distance value
* Distance: the critical distance values

These settings can be changed for 4 danger levels:
* Front: an obstacle is detected on front of the walker/ right behind the wheelchair. It is recommended to set this value higher than the others to detect frontal obstacles earlier.
* Danger; Near; Far: Three distance levels for lateral obstacles.

For all cases vibration and pulses can be turned off.
The M5Stack can hold two profiles at once. To change between the profiles you have to press Button C. You can change the profile every time, also when connected to your Android device to change the second profile respectively. The M5atom does not provide this functionality.
If you swipe further you will have an overview of the current sensor data. This diagram can help to find malfunctioning sensors.
Troubleshooting:
If you cannot find your M5Stack in the device list make sure both sides have Bluetooth turned on and that your Android device already knows your M5Stack (see first connection). You will know the Bluetooth on the M5Stack is turned on thanks to a blue “B”-sign appearing on the screen.
If you have already connected to another “Fauteuil IRISA”-device and now can’t connect, erase the old device from your Bluetooth list before restarting with the steps for a first connection.
