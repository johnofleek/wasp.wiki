# I2C
I2C is voltage level shifted as described here https://github.com/johnofleek/wasp/wiki/waspLogicLevels

I2C signals are described here https://github.com/johnofleek/wasp/wiki/WASP_J5_30W_header


# WP76 I2C example DS2483 I2C<->1-wire device 
VEXT set to internal 3V3 supply - this also provided the power for the I2c device
Scan for device on WP76 bus (note WP76 has /dev/i2c-4)

```
root@swi-mdm9x28:~# ls /dev/i2c*
/dev/i2c-4

root@swi-mdm9x28:~# i2cdetect -r 4
i2cdetect: WARNING! This program can confuse your I2C bus
Continue? [y/N] y
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- 04 05 06 07 -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- 18 -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- UU -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- --
```

DS2483 hardware had AD1, AD0 set to 0 V this sets the I2C seven bit address as binary  
001 1000  

Which is 0x18 as seen in the i2cdetect result above

## DS2482 module

It's probable that a module driver for the DS2482 is not available as standard in Legato Linux

```
root@swi-mdm9x28:~# modprobe ds2482
modprobe: module ds2482 not found in modules.dep
```

But could be added through the Legato kernel module method  
_This "may" be useful_  https://seahu.webnode.cz/_files/200000083-58f3659ef7/How%20to%20use%201-Wire%20bus-5.pdf
