S&S is the method/routine to save weather and other data onto memory each minute, and send it after a while.   

It should be possible to save the minute wise data up to a whole day.       
The available storage is not enough to save as much.      
After consideration of FRAM, Flash, NV Sram and EEPROM, an EEPROM was chosen to save the data.      
The voltage (5V), case (SO-8) for EEPROMs allows us to use EEPROMs up to 2Mbits.      
Here, a 2MBit (262144 Bytes) EEPROM, is installed onto the ZS-042 DS3231 RTC.      
These EEPROMS are Byte-wise and arranged in 1024 "pages", each "page" contains 256 Bytes.      
Whenever any Byte in a page is changed, that whole "page" (i.e. all 256 bytes) is erased and rewritten.      
Given the wear&tear concerns, we have to address and use EEPROMS by "pages".      
As of Jan 2018 our strings are around 110 Bytes, so each "page" can hold 2x 128 Bytes of pure string data.     
       
The addressing scheme to use the EEPROM is simple and straightforward:      
Each minute, we use the raw minute count of the RTC to form an EEPROM address pointer.      
The time from 00:00 to 11:59 equals minute 000 to 719.      
These minutes point to the according "page" from 000 to 719 of the EEPROM.      
From 00:00 to 11:59 (am) the first 128 Bytes of that page are used, and from 12:00 until 23:59 (pm), the second half is used.      
After the pointer is formed each minute, collected data can be written to the pointed location accordingly.      
The 128 bytes of data are best written in one batch, to minimize tear&wear.      
Arduino wire library limits batches to 40 Bytes or so. Use EEPROM library from stregen.      
The last byte of the 128 is reserved and used as a flag.       
For now, this flag just indicates if the data of that page was sent (00) or not (FF).      

