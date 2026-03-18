# Firmware Extraction Utilizing Arduino ISP
The objective of this project is to understand how firmware is able to be extracted/transferred between Arduinos as an ISP (in system programmer). It essentially a way to see how the mebeded systems can store code and how it can be processed. 

# Main Goals 
1. Use an arduino ISP programmer
2. Firmware extraction --> .hex files
3. Firmware being flashes onto another board
4. Understanding embedded systems and their tools

# Table of Contents
* [Setup](#setup)
* [Implementation](#implementation)
* [Words To Know](#words-to-know)
* [Citations and References](#citations-and-references)

# Setup
Here will be discussed how to setup system before implementation. 

### Materials 
- 2 Arduino Uno Boards (one for programmer, one for target board)
- Jumper wires
- A capcitor of 10 microF --> making sure it doesn't reset. 

### Wiring Up the System 
<img width="2668" height="1513" alt="image" src="https://github.com/user-attachments/assets/ba82a816-990b-4b5d-b0dc-abb9d99e11a1" />
The boards are connected utlizing something called SPI communication. Serial Peripheral Interface --> essentailly a system to connect microcontrollers. 
The pin layout can be confusing depending on the type of board/microcontroller being utilzied so be vigilent on what connects to what. 

#  Implementation
### 1. Upload the Arduion ISP sketch to the programmer arduino --> this will make it programmer. To upload the skectch go to the following: files --> examples --> arduino ISP --> then upload.<img width="1440" height="719" alt="image" src="https://github.com/user-attachments/assets/5e767191-49f4-433d-b013-bcd1589d1ecb" />
### 2. Now connect the boards as mentioned previously.
### 3. Download AVRDUDE / AVRDUDESS --> programming tool --> use this link: https://blog.zakkemble.net/avrdudess-a-gui-for-avrdude/
### 4. After downloading click on avrduddess.exe
### 5. Complete the following on the programming tool --> then click "Program!" -->  Now the blinky.hex file should be uploaded <img width="1589" height="838" alt="image" src="https://github.com/user-attachments/assets/264b351c-3624-4c26-b436-f0ddabd06efe" />
### 6. (FOR FUN) If you have a 3rd arduino  --> blink.exe --> find on desktop --> then follow the image below to program it. <img width="800" height="416" alt="image" src="https://github.com/user-attachments/assets/f2a146df-b62a-41e5-a476-9e5f50f1a8e1" /> Now you can do this over and over with mulitple arduinos.
### 7. Now you should be all done! Congrats fellow engineer you just flashed firmware onto an Arduino!

# Words To Know
1. Toolchain --> Basically software tools that can be used for uploading and ineracting with code. In this project --> Arduino IDE,  AVRDUDE / AVRDUDESS.
2. Debug Board --> This is essentially a board that is used for communication with another system. --> Utiilized for debuging/ reverse engineering.
3. Arduino ISP --> Allows for one arduino to act as programmer for another arduino/microcontroller.
4. Intel Hex --> A text format that shows binary firmware data after flash.
5. Binary Code --> Essentailly 0s and 1s that the arduino exports --> no and yes basically.


# Citations and References
[1]The Design Graveyard, “Clone Arduino Boards Easily: Step-by-Step Guide for Makers,” YouTube, Feb. 23, 2023. https://www.youtube.com/watch?v=paDmCuFRx4c (accessed Mar. 18, 2026).
‌

