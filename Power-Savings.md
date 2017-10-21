20. Oct 2017   
A few software and hardware solutions can be implemented to save power.  
Note: Percentages are in regards to their item's initial (100%) power  

A) Low-Power library. Just the "Idle Sleep mode" saves 50%.  
B) Using a $23 fan (now$8). The quality Papst fan runs much more efficient and saves 50%.  
C) Even more savings (ca.66%) by letting it run slower (needs external circuitry, but could be controlled by M (faster when high temp or high rH).  
D) Keeping the USB bridge reset.   (must make it easy to allow USB upload)  
E) Set unused Analog pins as digital and LOW, and unused Digital pins as OUTPUT and LOW. There are plenty  
F) Disable M's unused peripherals (ADC, SPI, UARTS, (WD)Timers, i2c)  
Note: PRR only applies in active (non-sleep) and idle modes. In other modes, those modules are already turned off.   
G) Killing the many useless LEDs (hopefully intelligently) of the M and Eth.   
H) Even kill the CC LEDs?  
I) Disconnect M's on board regulator, seems to save a few mA  
J) Reduce clock speed to 8MHz (all timing will change!!)  

[https://forum.arduino.cc/index.php?topic=442565.0 ](https://forum.arduino.cc/index.php?topic=442565.0 ) 
[https://www.gammon.com.au/forum/?id=11497](https://www.gammon.com.au/forum/?id=11497)  


