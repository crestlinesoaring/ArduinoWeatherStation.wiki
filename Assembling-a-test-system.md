## Introduction
The weather station software in this repository runs on an Arduino and depends on interacting with a number of hardware devices.  To effectively test software changes, you will need to assemble some subset of the system hardware and run code on that assembly.  This page describes how to assemble such a system.  It assumes you have already followed the instructions in [[Getting started]].

## Only 3 hardware units needed to get the software going:
Arduino Mega 2560 (the Brain)     
Ethernet shield (to connect via ethernet)  
Real Time Clock (EEPROM and time update)

## Arduino Mega 2560   
Rev3 is needed, can be a good clone   
https://www.amazon.com/Ethernet-Shield-Network-Expansion-Arduino/dp/B00AXVX5D0   
or this:     
https://store.arduino.cc/usa/arduino-mega-2560-rev3   

(don't forget a USB A to B Type Male cable to both power and connect your arduino to your dev machine)

## Arduino Ethernet shield R3 with micro SD connector   
A V5 clone    
https://www.amazon.com/dp/B00HG82V1A   
https://www.amazon.com/dp/B01E5JY7UU   
https://www.amazon.com/dp/B06XDZJT7Y   
   
are recommended, since the power-on circuitry of the original Adafruit:     
https://www.adafruit.com/product/201   
can cause problems in the field.    
For desktop usage, any Rev 3 clone (W5100) is fine.      

## Real Time Clock (RTC), EEPROM storage   
We're using the DS3231**N** (DS3231**M** can be used for Desktop use also) ZS-042 as a real time clock and as an EEPROM storage.  
https://www.amazon.com/SODIAL-3-3-5-5V-DS3231-Precision-Real-Time/dp/B00U8MO8O4   
https://www.amazon.com/TOOGOO-DS3231-AT24C32-precision-Arduino/dp/B078HD1LR4   
see     
https://forum.arduino.cc/index.php?topic=278270.0   
https://thecavepearlproject.org/2014/05/21/using-a-cheap-3-ds3231-rtc-at24c32-eeprom-from-ebay/   

## Dupont Jumper Wire Ribbon Cables    
To connect RTC and EEPROM unit to Mega   
A set with 10-20 each of Female/Female, Male/Female, and Male/Male, 20cm or 30cm long is recommended.    
.
.    
    
## Assembly   
Starting with the Arduino Mega 2560, first add the Ethernet shield by stacking it on top.  The 6-pin connector in the center of the Arduino should line up with the Ethernet shield.  Plug the Ethernet shield into an ethernet switch or router that has access to the internet.   

In the Arduino IDE, click File -> Examples -> DhcpAddressPrinter, upload that sketch, and open the serial monitor (making sure it is set at 9600 bauds).  If you get a message saying ```My IP address: xxx.xxx.xxx.xxx```, then the test is a success.  If not, you'll need to troubleshoot.

Now open Examples -> WebClient, upload the sketch, and watch the serial monitor.  If you see ```HTTP/1.0 200 OK```, plus some additional text, plus a long string of characters, then the test is a success.  If not, you'll need to troubleshoot.

Now run the FakeWebServer program in the tools folder of this repository (requires Visual Studio; Community Edition may be downloaded for free).  In the WebClient example, comment out the ```char[] server=``` line and replace it with ```IPAddress server(192,168,1,1);```, but with your computer's IP address.  Upload the sketch and make sure the FakeWebServer indicates an incoming connection.

Add RTC:   
https://www.instructables.com/id/Real-time-clock-using-DS3231-EASY/

Please note that a Baudrate of 115200 is used for the terminal.    
.    

## Additional peripherals needed for actual WX:

## Voltage and Current sensors   
Two INA219 are used to measure solar panel Volt&Amp, and Battery Volt&Amp.    
They are both modded (added shunt resistor) to withstand a higer current with less losses.   

## 4 Channel P-MOSFET Driver (YYD-3)   
Up to two such boards are used to turn on/off peripherals like the cameras and Ubiquiti internet link.   
https://www.ebay.com/itm/MOS-FET-4Channels-Pulse-Trigger-Switch-Controller-PWM-Input-Steady-for-Motor-LED/311810841864   
https://www.ebay.com/itm/4-way-FET-Pulse-Trigger-Switch-Module-DC-Control-MOS-20A-for-PWM-Motor-Pump-LED/181929254000   


## 4 Channel 12V Relay Board    
Used to briefly disconnect 12V power from most peripherals to allow for a reliable power off/on reboot.   
Can be 2 channel in future, since M will take over power control to cameras.  
https://www.ebay.com/itm/1CH-2CH-4CH-Relay-Module-Board-With-Optocoupler-H-L-Level-Triger-5-9-12-24V/264029008588   
https://www.ebay.com/itm/12V-2-Channel-Relay-Board-Module-H-L-Level-Triger-Contact-for-Arduino-Red/332235131966   


## Environmental Sensors   
One external and one internal BME280 (**5V!! versions needed!**) are used to measure internal (i.e. inside enclosure) heat and humidity, and external temperature.    
https://www.ebay.com/itm/New-BME280-Digital-Sensor-Temperature-Board-GY-BME280-I2C-IIC-SPI-Interface-5V/292563069504    
https://www.amazon.com/TOOGOO-GY-BME280-Pressure-Temperature-Arduino/dp/B075XH141L   
https://www.amazon.com/d/Temperature-Sensors-Probes/TOOGOO-Temperature-Humidity-Barometric-Pressure/B075LGSGJW   


## SD Card Reader   
A discrete micro SD card reader is used instead of the Ethernet shields' reader.   
https://www.instructables.com/id/Micro-SD-Card-Tutorial   


## Glueboard   
Connects/distributes most signals from Mega to Relays and Mosfet drivers, has DC/DC converter and controls power to the Ethernet Shield. Anemometer and speed sensor enter here.    
Also holds RTC with Pboot circuit and SD card reader.    
From Brain3 on the Glueboard is sandwiched between Mega 2560 and Ethernet shield.   



## Radio Link to the Internet
Ubiquiti NSM5 is used to connect MWX and her cameras to the internet.
To use the Ubiquiti radio link, first plug the NSM5 into the PoE adapter that comes with it, plug the PoE adapter into power, and connected your computer directly to the LAN port on the PoE adapter.  In Control Panel, go to Network and Sharing Center.  Right click on your wired Ethernet adapter and select Properties.  Click the "Internet Protocol Version 4 (TCP/IPv4)" option and click Properties.  Select "Use the following IP address" and enter 192.168.1.123 in the IP Address box.  Use a subnet mask of 255.255.255.0 and click Ok.  In a browser, go to http://192.168.1.20 (or whatever the NSM5 documentation specifies).

For testing, go to the Wireless tab and turn the Output Power all the way down.

