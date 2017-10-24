20. Oct 2017   
A few software and hardware solutions can be implemented to save power.  
Note: Percentages are in regards to their item's initial (100%) power.  
_italic means already implemented_  

A) Low-Power library. Just the "Idle Sleep mode" saves 50%.  
B) Using a $23 fan (now$8). The quality Papst fan runs much more efficient and saves 50%.  
C) Even more savings (ca.66%) by letting it run slower (needs external circuitry, but could be controlled by M (faster when high temp or high rH).  
_D) Keeping the USB bridge reset. (must make it easy to allow USB upload)_  
_Unfortunately, even when reset, the USB bridge consumes quite some mA!_    
_However, the USB bridge plus it's two LEDs can be easily isolated by cutting just three tracks._  
_In order to reconnect them when needed, those three disconnected tracks are hooked up to a header._  
_Now a simple jumper can be placed to power that whole section again._  
_Savings: ca 15mA (100%)_  
E) Set unused Analog pins as digital and LOW, and unused Digital pins as OUTPUT and LOW. There are plenty  
F) Disable M's unused peripherals (ADC, SPI, UARTS, (WD)Timers, i2c)  
Note: PRR only applies in active (non-sleep) and idle modes. In other modes, those modules are already turned off.   
_G) Killing M and Eth's many LEDs (practically)._  
_Knock off Eth Shield: cutting two traces (at via and RJ45 Jack)._  
_In order to repower LEDs when needed, a header pin can be inserted into the via._  
_A DuPont jumper wire connects them to 3.3V._   
_Mega: cut trace to Power LED._   
_Savings: ca 10mA_  
H) Even kill the CC LEDs?  
_I) Disconnect M's on-board regulator, seems to save a few mA_  
J) Reduce clock speed to 8MHz (will timing change??)  

[https://forum.arduino.cc/index.php?topic=442565.0 ](https://forum.arduino.cc/index.php?topic=442565.0 ) 
[https://www.gammon.com.au/forum/?id=11497](https://www.gammon.com.au/forum/?id=11497)  


