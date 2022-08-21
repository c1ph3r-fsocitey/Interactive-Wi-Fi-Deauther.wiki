# Welcome to the Interactive-Wi-Fi-Deauther- wiki!

## **Pre-requisites for the project:**

**1. ESP8266 Based Board (tested on):**
* NodeMCU  
* Wemos D1 Mini (recommended)

![nodemcu and wemos](https://user-images.githubusercontent.com/109020327/185747921-bdce7350-1a21-40c0-b3e2-7c23cb2b70b5.png)

**2. OLED**
* SSD1306
* SH1106 (recommended) 

![display](https://user-images.githubusercontent.com/109020327/185747290-eaa2d754-bc31-455a-99fc-cca21cc372f2.jpg)


**3. Tactile Push Buttons**


## **Wiring & Circuit Diagram**

### For Display and ESP8266 Board
![Screenshot from 2022-08-20 19-07-22](https://user-images.githubusercontent.com/109020327/185748703-8d8545f4-eaf3-4618-b66f-a8642e99d0df.png)

![Screenshot from 2022-08-20 18-59-14](https://user-images.githubusercontent.com/109020327/185748483-cb345d04-d25f-4b7d-8ac8-ff6c6700f0ec.png)


### Adding the Buttons
![Screenshot from 2022-08-20 19-27-00](https://user-images.githubusercontent.com/109020327/185749592-1fbd3fee-f331-4e09-94cc-94572b39ea2c.png)

![Screenshot from 2022-08-20 19-22-31](https://user-images.githubusercontent.com/109020327/185749602-41a411c7-a2a8-4b39-86b5-c3ff6febe9b4.png)

## Compiling the Code and Uploading it using Arduino IDE

### Step 1: 

Download the latest version of Arduino IDE from the official website:

[Arduino Official Website](https://www.arduino.cc/en/software)

### Step 2

Add the Following board managers: 
Arduino -> File -> Preferences

*    `https://arduino.esp8266.com/stable/package_esp8266com_index.json`
*    `https://raw.githubusercontent.com/SpacehuhnTech/arduino/main/package_spacehuhn_index.json`

![board managers](https://user-images.githubusercontent.com/109020327/185772527-77c5a844-0f53-4ae7-a787-c10ed2af0691.png)

### Step 3

Install the following Drivers for NodeMCU to ensure that the board is recognized by the system.

If none of the COM ports work correctly or you can't find any COM Port, you might need to install the drivers.
The driver you need depends on the UART (USB to Serial) chip that is used on your development board.
Depending on the chipset your NodeMCU has, here are the drivers:

* [💾 CP2102](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)
* [💾 CH340](https://sparks.gogo.co.nz/ch340.html)

![nodemcu_serial_modules](https://user-images.githubusercontent.com/109020327/185780546-4cb13566-00bd-453e-9f40-4b820c8d8ffc.jpg)



### Step 4

Install the following boards from the board manager:
 Tools -> Boards -> Board Manager

 *    Deauther ESP8266 Boards
 *    ESP8266

![image](https://user-images.githubusercontent.com/109020327/185772673-d483ae11-412a-45b1-89dc-87cde2e0aee6.png)

### Step 5

Connect the NodeMCU to the system.

![VID20220821130441 (1)](https://user-images.githubusercontent.com/109020327/185781136-80b942e5-21a1-4f51-9ac5-4b8938d88f67.gif)

### Step 6

Open 
* Folder (Interactive-Wi-Fi-Deauther--main) 
* -> esp8266_deauther 
* -> esp8266_deauther.ino

### Step 7

settings for the Board: 

* **If using a NodeMCU:**

Board: "DSTIKE Deauther"

Upload Speed: "921600"

Erase Flash: "only sketch"

Deauther Config: "DSTIKE Deauther OLED V6"


* **If using a Wemos D1 Mini:**

Board: Wemos D1 Mini

Upload speed: "921600"

Erase Flash: "only sketch"

Deauther Config: Hackheld Vega