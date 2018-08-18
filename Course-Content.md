### What is IoT ?
https://en.wikipedia.org/wiki/Internet_of_things
https://internetofthingsagenda.techtarget.com/definition/Internet-of-Things-IoT

The Internet of Things (IoT) is the network of physical devices, vehicles, home appliances, and other items embedded with electronics, software, sensors, actuators, and connectivity which enables these things to connect and exchange data,creating opportunities for more direct integration of the physical world into computer-based systems, resulting in efficiency improvements, economic benefits, and reduced human exertions.
The number of IoT devices increased 31% year-over-year to 8.4 billion in 2017 and it is estimated that there will be 30 billion devices by 2020. The global market value of IoT is projected to reach $7.1 trillion by 2020.
IoT involves extending internet connectivity beyond standard devices, such as desktops, laptops, smartphones and tablets, to any range of traditionally dumb or non-internet-enabled physical devices and everyday objects. Embedded with technology, these devices can communicate and interact over the internet, and they can be remotely monitored and controlled.

### ESP32 :

* https://en.wikipedia.org/wiki/ESP32
* https://www.espressif.com/sites/default/files/documentation/esp32_technical_reference_manual_en.pdf
* http://esp32.net/
* https://www.espressif.com/en/products/hardware/esp-wroom-32/overview
* https://esp-idf.readthedocs.io/en/latest/hw-reference/modules-and-boards.html

ESP32 is a series of low-cost, low-power system on a chip microcontrollers with integrated Wi-Fi and dual-mode Bluetooth. The ESP32 series employs a Tensilica Xtensa LX6 microprocessor in both dual-core and single-core variations and includes in-built antenna switches, RF balun, power amplifier, low-noise receive amplifier, filters, and power-management modules. ESP32 is created and developed by Espressif Systems, a Shanghai-based Chinese company, and is manufactured by TSMC using their 40 nm process. It is a successor to the ESP8266 microcontroller. 

![ESP32 Block Diagram ](https://github.com/Nabilphysics/IoT-6hours/blob/master/image/ESP32_Function_Block_Diagram.png)

**Features**
Features of the ESP32 include the following:
<br>Processors:<br>
CPU: Xtensa dual-core (or single-core) 32-bit LX6 microprocessor, operating at 160 or 240 MHz and performing at up to 600 DMIPS<br>
Ultra low power (ULP) co-processor<br>
Memory: 520 KiB SRAM<br>
Wireless connectivity:<br>
Wi-Fi: 802.11 b/g/n<br>
Bluetooth: v4.2 BR/EDR and BLE<br>
Peripheral interfaces:<br>
12-bit SAR ADC up to 18 channels<br>
2 × 8-bit DACs<br>
10 × touch sensors (capacitive sensing GPIOs)<br>
Temperature sensor<br>
4 × SPI<br>
2 × I²S interfaces<br>
2 × I²C interfaces<br>
3 × UART<br>
SD/SDIO/CE-ATA/MMC/eMMC host controller<br>
SDIO/SPI slave controller<br>
Ethernet MAC interface with dedicated DMA and IEEE 1588 Precision Time Protocol support<br>
CAN bus 2.0<br>
Infrared remote controller (TX/RX, up to 8 channels)<br>
Motor PWM<br>
LED PWM (up to 16 channels)<br>
Hall effect sensor<br>
Ultra low power analog pre-amplifier<br>
Security:<br>
IEEE 802.11 standard security features all supported, including WFA, WPA/WPA2 and WAPI<br>
Secure boot<br>
Flash encryption<br>
1024-bit OTP, up to 768-bit for customers<br>
Cryptographic hardware acceleration: AES, SHA-2, RSA, elliptic curve cryptography (ECC), random number generator (RNG)<br>
Power management:<br>
Internal low-dropout regulator<br>
Individual power domain for RTC<br>
5uA deep sleep current<br>
Wake up from GPIO interrupt, timer, ADC measurements, capacitive touch sensor interrupt<br>

### ### ESP 32 Module :
* https://esp-idf.readthedocs.io/en/latest/hw-reference/modules-and-boards.html
* https://www.youtube.com/watch?v=s12XuR7BJkw
* https://www.youtube.com/watch?v=-769_YIeGmI

Various company produce various ESP-32 based module for easy prototyping. Those boards includes USB communication, Power management, Display ,etc depends on manufacturer.

### Module that we are using : <br>
[http://s.click.aliexpress.com/e/cnLGXW0o](http://s.click.aliexpress.com/e/cnLGXW0o)
![](https://github.com/Nabilphysics/IoT-6hours/blob/master/image/image6.png)

**Installation :**
1) Install Arduino IDE from this link
   [https://www.arduino.cc/en/Main/Donate](https://www.arduino.cc/en/Main/Donate)

2) Install CP210X Driver if needed<br>
   [https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)
  
3) Open Arduino IDE > File > Preferences > Additional Board Manager URLs > Copy and Paste below link
   https://dl.espressif.com/dl/package_esp32_index.json
 
if you have installed ESP8266 previously use separate above link with comma.  
![](https://github.com/Nabilphysics/IoT-6hours/blob/master/image/image2.png)
4) Tools > Boards > Boards Manager > “Type ESP32” > Install 
![](https://github.com/Nabilphysics/IoT-6hours/blob/master/image/image9.png)

**Test With LED Blinking Code :** 
Attach LED with a 1K resistor . If your module have built-in LED than make sure you enter the right GPIO(General Purpose Input Output) Pin. Now copy and paste code and upload to board. 

```
int LED_PIN = 2;
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_PIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_PIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(500);                   	
  digitalWrite(LED_PIN, LOW);	// turn the LED off by making the voltage LOW
  delay(500);                
}
```
**Programming Options for ESP32 : **
 
Input, Output, PWM, Interrupt, WiFi AP, WiFi Scan, WiFi Connect, Web server, Bluetooth Normal, Bluetooth BLE, OTP, SD Card, HTTP Connection, File Server, SPI, SPIFFS, ESP NOW, DNS Server , etc

**GPIO Output : **<br>
General Purpose Input Output (GPIO) . When HIGH output is 3.3V and 0 when LOW<br>

In setup. Usually setup function contains code those are necessary for configure ESP32 Board. <br>
Step 1 : pinMode(GPIO , OUTPUT);<br>
Step 2:  digitalWrite(GPIO , HIGH);<br>

if we need delay than call delay(ms) e.g. delay(1000) means wait 1 seconds or 1000 milliseconds<br>
we can use array to control multiple GPIO to create pattern output. e.g. running light<br>

**GPIO Input :** <br>
We can use button input to call any event.<br> 
Circuit : A button has to connect with GPIO pin and GND. Input pullup should be activated. Teacher will explain about circuit and what is input pullup and pulldown.
```
pinMode(4, INPUT_PULLUP); 
// GPIO 4 pin as input and also internally connected with HIGH to avoid noise
uint8_t pinState = digitalRead(0);
//uint8_t means 8 bit integer . digitalRead will read pin state(HIGH or LOW) of GPIO pin.
```