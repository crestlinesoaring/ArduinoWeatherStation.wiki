## This is the Composition of the MWX data string (WeatherString) values.   
It consists of time&date and weather data and other telemetric info.   
The WeatherString is assembled each minute.   
Values are comma separated.

This line is used for the examples below:   
15:45,1/6/2019,13.0,18,225,,,,,M,21s,,8.27,100,0221,13.6,-018,13.33,27:26,,1,-1732   


| Position | Function  |  Pattern  |  Unit  |  Example |
|----------------------------|------------------------------------------------|------------------------------------------------------|----------------------------------------------------------------------|----------------------------------------------------------------------|
1| time | hour:minute||15:45
2| date | month/day/year||1/6/2019
3| Wind speed | 12.3 | mph |13.0
4| wind speed | 12 | mph |max over 5 minute gust|18
5| wind direction | 360 | degrees|225
6| _outside temperature_ | _F_
7| _outside humidity_ | *123* | *%RH*
8|*outside barometric pressure*| *12345*| *hPa*
9| *outside barometric pressure delta* | *12345 | *hPa*
10| location string (M for Marshall, L for Lance, D for DJ) || M
11| Software version string | 12x || 21s
11| Hardware version string String(wxHWVersion*
12| *inside temperature* | *F?*
13| inside temperature | 12.34| C | 8.27
14| inside humidity | 123|%RH | 100
15| Solar Panel Current | 1234 or -1234| mA | 0221
16| Solar Panel Voltage | 12.3| V | 13.6
17| Battery Current | 1234 or -1234| mA | -018
18| Battery Voltage | 12.34| V | 13.33
19| run time | hour:minute:second | |27:26