### Objective
To document possible WASP ULPM wakeup sources 

### Tested on 
| OS | Modem(s) |
| --- | --- |
| 16.10.3_7776bb75a488e0db67b0d24975b46dd0_modified| WP8548 |


### Testing the wakeup sources
Set the wakeup event conditions as per the following examples 

Via a shell e.g. (root@192.168.2.2)

```
pmtool bootOn gpio 38 rising
pmtool bootOn timer 1000
pmtool bootOn adc <adcNum> <pollingInterval> <bootAboveValue> <bootBelowValue>
```

Test wakeup on event   

```
pmtool shutdown
```

Apply an appropriate signal voltage to the input under test and observe the WP exit ULPM and reboot.  

Note that after a ULPM cycle all volatile data will be reset as the OS starts as per a power on reset. 

### connections for Hardware wakeup sources

The signals used are directly connected to the WP module.  
Make sure hardware signal sources are compatible with the module type and the inputs used.  
In the case of the WP8548 the inputs are 1V8 compatible.  


Note that the level translator doesn't work in ULPM. In ULPM GPIO 38 on J5 will not change the state of WP GPIO 38 - hence the need for the direct connection.   

![WASP_ulpmInputs.png](https://github.com/johnofleek/wasp/blob/master/WASP_ulpmInputs.png)  

### other information
Note that ULPM mode disables V_CORE, USB .... 
