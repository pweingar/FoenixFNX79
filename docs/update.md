# How to Update FNX79 Firmware

## Install STM32 Cube Programmer

In order to download the updated firmware into the keyboard, you will need to use the STM32 Cube Programmer software.
It is free to download, but you will need to provide your e-mail address.
You can request the software on their [website](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stm32cubeprog.html).
Once you have completed the request form, they will send you a download link to the e-mail address you provide.
Once you download the file, you will be able to install the programmer in the usual manner for your system (the programmer
is available for Windows, Linux, and Mac, so the installation process varies).

## Connect the ST-LINK USB Programmer

The keyboard uses the four-wire programming interface using SWCLK and SWDIO. The pads are available on the bottom of the keyboard and are (in order): SWCLK, SWDIO, 3.3 volt, and GND. Your keyboard should have included an ST-LINK v2 USB programmer and the necessary cable to program the keyboard.

IMPORTANT NOTE: when you connect the programmer to the keyboard, you either want to make sure that the keyboard's PS/2 cable is disconnected or do not connect the +3.3 volt lead from the programmer. Power must come either from the host computer or from the USB programmer but not both! I recommend unplugging the keyboard from the computer and just using the USB programmer.

Here is a close-up picture of the programming pads on the bottom of the keyboard. I have soldered a 90° header to my board, since I was actively working on and debugging the firmware. You keyboard will likely not have anything soldered here.
Your ST-LINK cable should have included a straight, four-pin header that you can hold against the programming pads when it's time to connect to the keyboard.
The programming process is pretty quick, so you will not need to hold the pins against the pads for very long.

![Programming Pads](img/interface.png)

Here is a picture showing the ST-LINK programmer connected to the keyboard:

![Programmer Connected](img/connected.png)

## Flash the Updated Firmware

1. Open the STM32 Cube Programmer
2. Ensure that the USB programmer has a good electrical connection to the programming pads on the keyboard and click "Connect". You will need to keep the keyboard and programmer in contact until the following steps are completed.

![Step 2](img/step_2.png)

3. Switch to the download tab

![Step 3](img/step_3.png)

4. Erase the existing memory
    1. In the "Erase NVM memory" tab, select all memory blocks
    2. Click "Erase selected"
5. Click "Browse" and select the firmware binary file to download.
6. Check "Verify programming"
7. Click "Start Programming"
8. A message should appear in the log panel indicating if the download was a success.

![Step 4 - 7](img/step_4_7.png)