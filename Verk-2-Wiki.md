# 1. Að vinna með hliðræn gildi.

## Hvað er átt við með duty cycle í PWM?
### duty cycle er brot eitt tímabils þegar kerfi eða merki er virkt. Við tjáum venjulega duty cycle sem hlutfall eða prósentu. Tímabil er sá tími sem
tekur merki að ljúka fullri ON-OFF hringrás

## Afhverju skilar analogRead() heiltölu á bilinu 0-1023?
### Vegna þess að hliðstæða til stafræna breytirinn (analogRead) er tíu bita tæki og PWM teljarinn (analogWrite) er átta bita.
## kóði
[code](https://github.com/fannarfent/VESM2VT05BU/blob/main/Fade.ino)
## video
[video](https://github.com/fannarfent/VESM2VT05BU/blob/main/video0%20(4).mp4)

# 2. HC-SR04 Ultrasonic Sensor.

## Hversu nákvæmur er sendorið:
 
### 2cm til 400cm
## kóðinn
[code](https://github.com/fannarfent/VESM2VT05BU/blob/main/sketch_mar23b.ino)
## video af sensor í gangi

[video 1](https://github.com/fannarfent/VESM2VT05BU/blob/main/video%201.mov)







# 3. LCD skjár.
## Afhverju er R/W tengt í GND?
### Þetta neyðir það í Write mode
## Ahverju þarf að stýra LCD1602 með nokkrum pinnum (4 eða 8) á sama tíma? útskýrðu!
### því skjárinn virkar í 4 bit eða 8 bit system til að displaya t.d. texta og annað slíkt
## video af LCD

# 4. Ultrasonic og LCD
## Hvernig getur hitastig og raki úti haft áhrif á fjarlægðarmælingar með HC-SR04?
### það getur truflað hljóðbýlgjunar sem sensorið sendir frá sér
## link að kóða
[code](https://github.com/fannarfent/VESM2VT05BU/blob/main/lcd_gaming.ino.ino)
## link að video
[video af þessu](https://github.com/fannarfent/VESM2VT05BU/blob/main/FullSizeRender.mov)