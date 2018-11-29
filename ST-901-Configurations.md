

Instructions to configure
Send a SMS with the fowling commands to your GPS Phone Number:

`RESTART` restart Command    
`FORMAT` Reset Command  
`RCONF` Tracker will reply with all configurations  

`ST-901` software versions  
`ID: 123123123,` tracker ID  
`UP:0000,` password, default is 0000  
`U1:000351123123123,` first control number  
`U2:,` second control number  
`U3:,` third control number  
`MODE:GPRS,`  working mode, default is GPRS  
`DAILY:OFF,` Daily time report, default off  
`POWER ALARM:OFF,`  
`ACCSMS:OFF,`  
`ACCCALL:OFF,`  
`GEO FENCE:OFF,`  
`OVER SPEED:OFF,`  
`VOICE:ON,`  
`SHAKE ALARM:OFF,`  
`SLEEP:OFF,`  
`APN:hologram,tmn,tmnnet,` [What is APN?](https://en.wikipedia.org/wiki/Access_Point_Name)  
`IP:45.112.204.101:8090,` server IP and Port  
`GPRS UPLOAD TIME 1:20,`  
`GPRS UPLOAD TIME 2:20,`  
`TIME ZONE:00`  

1. Set control Number  
`Number+pass+blank+serial`  
Ex:00351333444555000 1  
GPS will reply `SET OK`  

2. Working Mode  
**SMS Mode:  **
SMS if you want to control only by SMS.  
`700+Password`  
Ex: 7000000  
Reply: `SET OK`  
**GPRS Mode (Default)**  
`710+Password`  
Ex: 7100000  
Reply: `SET OK`  

3. Change Password  
`777+New Password+Old Password`  
Ex: 77712340000  
Reply: `SET OK`  

4. Get Location with Google Link  
Two ways: Call your GPS Number or  
`669+Password`  
ex: 6690000  

5. Change Time Zone  
`896+Password+Black+E/W+HH`  
ex: 8960000 E00  
E - East, W - West, 00 Timezone  

16. Set the IP and Port
`804 Password + Blank + IP + Black + Port`  
ex: 8040000 45.112.204.101 8090  
Reply: `SET OK`



