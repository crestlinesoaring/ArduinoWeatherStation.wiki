We try to use as many off the shelf components, of which some need slight modifications.    
Below is a list of those soft and hardware mods.   

**Software:**   
Mega:   
The Mega bootloader needs to be changed to one which allows for remote updates.   
Bootloader updates are made via an ISP port. An USBasp with updated firmware (to allow >64K bootloaders) is plugged onto that ISP port for the bootloader update. The TCP settings need also to be stored in M's EEPROM.   
In future it would be great to program actual current software and the TCP settings right with the bootloader.   

USB AVR:   
The Mega has another AVR (16u2) on board which takes care of the USB communications. However we don't use USB at the weather station and the 16u2 consumes much power for a function which is unused (updates are made remotely).  

Nico was kind enough to add a power down capability for the 16U2 with his excellent
[Nico HoodLoader2](https://github.com/NicoHood/HoodLoader2)   
So now the 16U2 goes to sleep after no USB connection is detected.    
That chip has it's own ISP port so updating it is as easy as the main Mega AVR.   

**Mechanical**   
Strengthen the plastic shaft of the mechanical Anemometer.
Really simple, see below guide but I used M3   
https://blogskyeweather.wordpress.com/2016/10/07/anemometer-improvement/   

Use M3x12mm screw to strengthen the plastic shaft which holds the anemometer cups and mini-bearing (5x10x4mm)    
Drill 2.3mm-ish hole and thread with M3.   
Cut off plastic blob at end of ballbearing.   
M3 head rests on ballbearing inner ring's edge.   
Tighten M3 Nut at the other end, glue.   
In operation since Sep 2017.   


