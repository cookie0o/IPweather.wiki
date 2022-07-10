# Commands:  

- Import module:  
command: `from IPweather.IPweather import *`  

- Get IP:  
command: `get_IP()`  

- Get weather by IP:  
command: `weather.IP(IP‏‏, *)`     
2.Value: `Current-Weather‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
3.Value: `Location‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
4.Value: `Temperature‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
5.Value: `Humidity‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
6.Value: `Wind-speed‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
7.Value: `Date-Time‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
   
- Get weather by LOCATION:  
command: `weather.LOCATION(LOCATION, *)`   
2.Value: `Current-Weather‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
3.Value: `Temperature‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
4.Value: `Humidity‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
5.Value: `Wind-speed‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
6.Value: `Date-Time‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False` 
   
- Get weather by LAT,LONG coordinates:  
command: `weather.LAT_LONG(LAT,LONG, *)`   
2.Value: `Current-Weather‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
3.Value: `Location‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
3.Value: `Temperature‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
4.Value: `Humidity‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
5.Value: `Wind-speed‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`  
6.Value: `Date-Time‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎-e.g.; True, False`
***

# Example response:

- Get IP:  
`xxx.xxx.xxx`  

- Get weather:  
`['Cloudy', 'South Holland', '17°C', '79%', '5km/h', 'Saturday 10:00 PM']`  
‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎‎‎‏‏‎ ‎‎‎‏‏‎ ‎‎‎‏‏‎ ‎‎‎‏‏‎ ‎‎‎‏‏‎ ‎‎‏‏‎ ‎‎‏‏‎ ‎I   
 ‎‏‏‎  ‎‏‏‎  ‎‏‏‎  ‎‏‏‏‎  ‎‏‏‎‎not in response when using `weather.LOCATION`   
***



