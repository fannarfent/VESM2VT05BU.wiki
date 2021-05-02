# 5.1 Interrupts (2%)
## Hvernig notar þú interrupts?
### þú notar það t.d með attachinterrupt(0(sem er þá hér d pin 2),buttonpressed(sem er function sem verður kallað á),RISING(sem er triggerið fyrir interruptið, sem er í þessu dæmi high)
## Hvenær er heppilegt að nota interrupts. komdu með dæmi?
### Það er fínt að nota interrupts þegar þú vilt að forritið keyrir annað function Þegar eitthvað gerist sem þú hefur sett sem triggerið t.d ef digital pinið sem þú ert að nota fer frá low til high eða öfugt
## Hvað eru volatile breytur?
### volatile breytirinn tryggir að breytingar á ástandsbreytunni sjást strax í loop(). Án volatile breytisins getur ástandsbreytan verið sett í skrá þegar farið er inn í aðgerðina og yrði ekki uppfærð lengur fyrr en aðgerðinni lýkur.
## ég get ekki runnað codeið því ég fæ bara þetta error message:
### Arduino: 1.8.13 (Windows 10), Board: "Arduino Nano, ATmega328P (Old Bootloader)"

WARNING: library Arduino_Low_Power claims to run on samd, nrf52 architecture(s) and may be incompatible with your current board which runs on avr architecture(s).

In file included from C:\Users\Fannar Orn\Documents\Arduino\sketch_may02a\sketch_may02a.ino:1:0:

C:\Users\Fannar Orn\Documents\Arduino\libraries\Arduino_Low_Power\src/ArduinoLowPower.h:7:2: error: #error The library is not compatible with AVR boards

 #error The library is not compatible with AVR boards

  ^~~~~

exit status 1

Error compiling for board Arduino Nano.



This report would have more information with
"Show verbose output during compilation"
option enabled in File -> Preferences.
### ![](https://github.com/fannarfent/VESM2VT05BU/blob/main/image0.jpg?raw=true)
# 5.2 SPI samskiptastaðallinn. (1%)
##
# 5.3 SPI samskipti milli tveggja Arduino. (3%)
##
# 5.4 
[video](https://www.youtube.com/watch?v=FUS2ncRHurc&ab_channel=lilice)
## 5. Til hvers er IRQ pinninn og hvernig væri hægt að nota hann td. fyrir fjarstýrða bílinn?
### hægt að nota til að staðfesta að skipunnin sem var sent hafi náðst til réttan stað
# 5.5 Þráðlaus samskipti í báðar áttir með tveimur Arduino. (3%)
## <get klárað seinna en skil alveg hvernig er gert>
# 5.6 Inter-Integrated Circuit (I2C) Protocol (1%)
## I2C notar message og address, hvað er það og hvernig virkar það?
### Með I2C eru gögn flutt í skilaboðum. Skilaboðum er skipt upp í ramma gagnanna. Hver skilaboð eru með heimilisfangaramma sem inniheldur tvöfalt heimilisfang þrælsins og einn eða fleiri gagnaramma sem innihalda gögnin sem send eru. messagið inniheldur líka addressið á slaveinu 
## Hvað er hægt að senda mikið af gögnum (bits) í einu?
### max stærðinn eru 8 bits
## Hver er helsti munurinn á SPI og I2C?
### L2C
* Notar aðeins tvo víra
* Styður marga meistara og marga þræla
* ACK / NACK hluti veitir staðfestingu á því að hver rammi er fluttur með góðum árangri
* Vélbúnaður er minna flókinn en með UART
* Vel þekkt og mikið notuð siðareglur
* Hægari gagnaflutningshraði en SPI
* Flóknari vélbúnað sem þarf til að innleiða en SPI
# 5.7. I2C með tvo Arduino (3%)
## <geri þetta seinna>
# 5.8 MPU6050 (3%)
## Kynntu þér MPU6050 og settu upp verklega bæði kóðadæmin í greininni.
[video](https://www.youtube.com/watch?v=aKTRy2XFKMU&ab_channel=lilice)
## Hvernig virkar MPU6050 og hvað að er hægt að gera með honum?
### MEMS Accelerometer: Þessi uppbygging er hengd upp með polysilicon spring. Það gerir uppbyggingunni kleift að beygja á þeim tíma þegar hröðuninni er beitt á tiltekna ásinn.
### MEMS Gyroscope: MEMS skynjarinn er samsettur af sönnunarmassa (sem inniheldur 4 hluta M1, M2, M3 og M4) sem er haldið í stöðugum sveifluhreyfingum þannig að það bregst við coriolis áhrifunum. Þau hreyfast inn og út samtímis í lárétta planinu.
## Hvað gera XDA og XCL pinnarnir?
### XDA er ytri I2C gagnalínan. Ytri I2C bus er til að tengja utanaðkomandi skynjara.

### XCL er ytri I2C klukkulínan.
# 5.9
### <Hafði ekki tíma>
