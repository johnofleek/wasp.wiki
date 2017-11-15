## Modifying the 000-632-02 WASP PCA to achieve low current operation

 __WARNING - FAILURE TO MODIFY THE PCA CORRECTLY WILL DAMAGE THE WASP AND THE WPxxxx MODULE__

The board has to be powered from an external power supply with suitable for direct connect to the WPxxxx module fitted to the WASP and also the WASP

In order to reduce current modifications are required to the PCA
1. Remove R23
2. Add U5
3. Remove J1
4. Remove J19
5. Remove J7
6. Fit J8
7. Fit Mod. wire from C9 VCORE (1V8) to J5 PIN 25
8. Fit a jumper wire from J5 PIN 25 TO J11 round pin


The following diagram indicates the wire modes required to the PCA    




![text](https://github.com/johnofleek/wasp/blob/master/lowPowerWaspPowerPath.png)


