## Overview
The FYSETC E4 board is a compact (size 90mm x 67mm) 3D-printer board that is well suited for replacing defective Mainboards of Skywatcher Mounts or generally upgrading them to OnStepX.

It comes with 

* ESP32 WROOM 32 module 
* 16M flash
* 4 x TMC2209 stepper drivers soldered on-board

It does not have enough external pins to allow for every possible feature of OnStepX but the most relevant usecases can be covered.

## Configuring the Hardware

There are several ways to configure serial communication for the TMC2209 chips. 

### Z-Min as TX pin
This first solution is the default configuration in OnStepX, it uses the Z-Min GPIO Port to free up as many usefull GPIO ports as possible:  
![E4-default](https://user-images.githubusercontent.com/6280531/171487448-0f5c3bce-5240-41f3-adb2-72fe072f3a4f.png)

### SCL/SDA as TX/RX pin
When freeing valuable GPIO ports is not needed then the most simple solution is to use the E4 board in factory configuration that uses SDA/SCL pins for communication. Make sure that the board is jumpered as defined in FYSETC documentation:
![](https://github.com/FYSETC/FYSETC-E4/raw/main/images/E4%E9%A9%B1%E5%8A%A8%E8%B7%B3%E7%BA%BF.png)

### TX0/RX0 as TX/RX pin
