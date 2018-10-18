Hi all,
this is the list of tasks which need to be implemented, with priority top down.


WIP A) Power management, (Work in process)     
Most urgent is a scheme to power the cameras up if conditions (time of day, battery status, good, strong sunshine) allow for it.   
Right now, we would need to manually remotely turn them on each hour (they get turned off by Pboot each hour).   
Please see [CB] below, and https://github.com/crestlinesoaring/ArduinoWeatherStation/wiki/SaS-(Save-and-Send).

B) Batch Data saving (SaS, Save and S...).  
During nights or low power mode, data will still be collected each minute and should be saved up to several hours.  
At nights or during power saving modes only weather data needs to be saved.   
If there is space for one extra byte, voltage of the battery would be really great.  
For voltage we would need only one byte (hex, 1-254 each digit = two millivolts).   
The voltage from battery should be subtracted by 10V, and the rest is represented with 1-254 (10.02V...15.08V)  
"0" means the battery is below 10V.   
"255" mean above 15.08V.  

Lance came up with a nice compression which saves much space.  

A 2Mbit EEPROM was added to the RTC, allowing for days of data storage.   
http://www.ebay.com/itm/RTC-Real-Time-Clock-Memory-Module-For-Arduino-DS3231-AT24C32-IIC-Precision-/141135165489  
https://edwardmallon.wordpress.com/2014/05/21/using-a-cheap-3-ds3231-rtc-at24c32-eeprom-from-ebay/  

Brain3 will also have an SD Card reader if needed.
https://www.adafruit.com/product/1895  
https://www.adafruit.com/product/1897    

C) batch data transmissions (SaS, S... and Send)   
This routine is part of SaS and gets called for sending saved data. It sends all accumulated data until empty.  
Data can be from nights or during power saving modes (each 5 or 10minutes or 1h).  
And while everything is turned on already, all current "non weather" data (BME's data (temperatures, humidities), current/voltage (INA's) etc should be sent also.  

D) use ping before transmission  
Some "Ping" checking should be done before starting transmissions.  
In case no ping replies, when LZ or internet in general is down, abort pings and that transmission after 20 seconds.  
All data will be saved and tried to be retransmitted next time.  


H) Change program from loop based to (each minute) interrupt driven.    
Interrupt powers/wakes sensors, takes a snapshot of data, saves data and turns off everything and goes back to sleep.   
Pboot delivers the minute interrupt to M.

I) self test  
Check all peripherals (i2c handshakes and valid reported data from sensors) and the pins of vane and speed after each reboot.   
Right now, several separate programs have to be flashed just to check some specific peripherals.  
For production, it would be great if there would be a stripped down WX program with more thorough self tests.  

J) use non-blocking i2c and several (soft) i2c routines  
Right now (Aug 2018), if power to the sensors is low, the program gets stuck and never recovers, even if voltage goes up again.  
Sometimes, if INA's current (A) is too high, it blocks the whole i2c bus.   
Please use a separate (soft) i2c bus only for the RTC. RTC is very important for turning on U etc.  
Use the internal i2c bus for other internal stuff, but use non-blocking library.  
Use a separate (soft) i2c bus only for the external sensors/stuff.  

K) Try out a remote update via remote reset, maybe while one of us are around the MWX.  
Just to see if/how it might work...  
During day, start pinging MWX from MarshPi.   
Issue the remote reset.  
Time of no replies to pings should be just a few seconds, after which the TFTP can be started.  
M will continue after 10 seconds if not receiving any TFTP update.  

L) add temperature emergency shutoff  
Hibernation (P0, see wiki) mode if temperature goes above 50C  
low power mode P1 if temperature is above 40C  
reduce CC if temperature goes above 35C (like 350mA?)  

M) Soft-Pboot. Since Rel2 and Rel4 and U won't be under the Pboot control anymore, they must be turned off/on by the M each 12/24 hours.  




[CB] [CB] [CB] [CB] [CB] [CB] [CB] [CB] [CB] [CB] [CB] [CB] 
Once CameraBox [CB] is installed:


WIP [CB]2) turn on/off cameras  
by time and/or WX condition? See also power management.  

[CB]3) Add external BME for external temperature etc.

[CB]4) Sense/record the radar/alarm   
Cameras will be hardwired to the intrusion radar to turn on, and that incident should be recorded by timestamp.   
If something happened, the timestamps make checking the camera footage much easier.   

[CB]5) Speed display (Ken?)  
Briefly display the max and min speed (during the last 5 minutes with 7 segments + dots) and the actual speed.  
Not sure how this should be, still open.    
[CB] [CB] [CB] [CB] [CB] [CB] [CB] [CB]   



DONE DONE DONE DONE DONE DONE DONE DONE DONE   

[CB]1) DONE state after Pboot.   
All 12V peripherals (except U) will be turned off during a reset or Pboot!!   
Note, in Brain3 a 28 second delay was added to the camera drivers, so if they were on, they'll stay on until after Pboot. They stay off if they were off before Pboot.    
Pboot was not designed to be each hour and cannot keep track of the on/off state of the peripherals (U, Cameras, speed display etc) during/after the 5V hourly Pboots.  
The M holds and controls the on/off state of those peripherals, and must save them and reapply them after a Pboot (like with the U and Eth currently).  
Note:  
Cameras can be turned on by the hard wired intrusion radar directly.  


E) DONE add temperature emergency power down  
Hibernation mode (P0, see wiki) if internal temperature goes above 50C to avoid runaway situation   
Low power mode (P1) if temperature is above 40C  
Reduce CC if temperature goes above 35C (like 350mA?) [how? via CC's NTC?]  


G) DONE Move BME's "degrees in Celsius" (thank you Lance for the BME's C!) into RTC temp slot, use current BME C for your F?   
This is just for internal temperature until the CameraBox is hooked up.  
Or please put BME C right into it's designated ("internal temp") spot.    
I think this is done already, thank you, Lance!   

  
F) DONE Extend morning "on" time to 1h before sunrise again.  


C) DONE but untested - prepare/setup remote updates through AJX/MarshPi
https://github.com/codebndr/Ariadne-Bootloader
setup TFTP so it won't serve/upload the program anymore after it did that once successfully.

E) DONE but untested and suboptimal - add remote resetting through a simple web server
After TFTP is prepared for updates, we need to initiate a remote reset to give the bootloader the chance to download the new program via TFTP.
details 
https://github.com/codebndr/Ariadne-Bootloader

P) DONE - Cosmetics serial string formatting

Q) DONE - multiply current by two, I won't have time to calibrate and do all that stuff. *2 is good enough.


