SaS (Save and Send) is the method/routine to save weather and other data onto memory each minute, and send the accumulated (minutes') data after a variable time to CSS.   
The variable time of saving vs sending can range from 5 minutes to a whole day.   

Data/Memory:   
As of Jan 2018 our raw data is 50 Bytes per minute (check!)  
A regular day has 24 x 60 =1440 minutes.
Since resets and reboots may happen during the data saving, a 73KByte (1440 x 50Bytes=72000 Bytes) non-volatile storage is needed. 

Memory:  
M's available storage is not enough to save as much.      
After consideration of FRAM, Flash, NV Sram and EEPROM, an EEPROM was chosen to save the data.      
The voltage (5V) and case (SO-8) used here allows us to use EEPROMs up to 2Mbits.      
A 2MBit (262144 Bytes) EEPROM is installed onto the ZS-042 DS3231 RTC.      
These EEPROMS are Byte-wise and arranged in 1024 "rows/lines" with each "row" containing 256 Bytes of memory. 
The arrangement can be considered as aa array of 1024 lines with 256 bytes each line.     
Whenever any Byte in a "row" is changed, that whole "row" (i.e. all 256 bytes) is erased and rewritten.      
   
Addressing:  
To simplify the addressing (and to reduce wear&tear), the EEPROM is addressed by its "rows".      
Given the 50 bytes of data for every minute, each 256 Bytes "row" can hold up to 5 minutes of uncompressed raw data.
At the end of each 50 bytes an additional Byte is used as a flag.  
This gives 5 minutes x (50 Bytes + 1 Byte) = 255 Bytes.      
       
The addressing scheme to use the EEPROM is simple and straightforward:      
Every minute the program runs, we strictly use RTC's minute count at that time to form that minute's direct EEPROM address and location in it's according "row".      
The time from 00:00 to 23:59 equals minute 0 to 1440.   
As mentioned 5 minutes of linear data are stored in each "row".  
1440 minutes divided by 5 minutes = 288 "rows".  

Once the address is formed, the data of that minutes is stored.   
At the end of those 50bytes minute data a flag is set.
For now that flag only denotes if the data has been transmitted to CSS or not.  

(Note: Arduino wire library limits transfers to 30 Bytes or so. Use EEPROM library from Christensen.)      

Function parameter:  
Depending on time (nights) or power (low power condition) or bad weather (strong north winds), the variable handed to this routine can be the default 5 minutes, or from sunset until sunrise (nights), or hourly (bad weather), or 12 hours (low power).  
The nonvolatile SaS variable can be updated/changed by the program depending on conditions like power etc.

Sending:   
When the RTC's time carries :x0 minutes or :x5 minutes in it's last digit, the current RTC time plus the SaS variable are used to determine if the accumulated minutes have to be sent or not.
A nonvolatile SaS "line" counter is set to RTCtime minus SAS and the first line is read and checked for the 5 consecutive 51st flags (Bytes).
If that byte is "FF" it means it has been sent (or no data was recorded for that minute) and the next 51st flag is checked.
Once a "0" flag is encountered, the data of that minute is sent and the flag is set to "FF".
This continues until the current minute, when all data has been sent.
Now SaS is set to the current time.
TBC
 

Once a line has been sent (successfully??), the flags at the end of each minute (51th Byte) which was sent is erased.

