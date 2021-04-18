### Verkefni 4 - Mótorar (7%)

# 4.1. Rafþéttar (e. capasitors) og Transistorar (1%)
## Hver er munurinn á rafhlöðu og rafþétti?
### Rafhlaða býr til rafmagn en rafþétti geimir það.
## Hvað gerir transistor?
### tekur smá straum og magnar hann upp.
## Hvað heita lappirnar á transistor?
###  base, collector, and emitter.
# 4.2. Servo Motors (2%)
[video](https://www.youtube.com/watch?v=XhSh4GqdY4k&ab_channel=lilice)
## Afhverju er heppilegt að nota rafþéttir með servo motor?
### þannig að mótorinn geti haldið áfram að ganga í smá stund eða til að koma því að upprunulegu staðsetningu
## Hvað snýst servo motor margar gráður þegar hár púls (e. pulse) varir í 1.5 millisekúndur?
### 90 gráður
# 4.3. DC Motors (1%)
[video](https://www.youtube.com/watch?v=8smSBiqSHNY&ab_channel=lilice)
## Afhverju þurfum við að nota PWM pinna til að stýra DC mótor?
### til að get notað hluti einns og analogwrite til að stjórna hraðanum
## Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor?
###  Transistorinn er einns og rofi sem stjórnar powerið sem fer til mótorsinns, viðnámið takmarkar strauminn sem flæðir í transistorið gegnum grunninn, Díóða leyfa aðeins rafmagni að renna í eina átt
## Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?
### DC mótorar eru fljótir og samfelldir snúningshreyflar aðallega notaðir fyrir allt sem þarf að snúast með mikilli snúningi á mínútu. Til dæmis; hjól bíla, viftur o.fl. Servó motor eru með mikið torque, hratt, nákvæman snúning í takmörkuðu range.
# 4.4. H-Bridge (1%)
## Hvað er hægt að gera með L293D?
### L293D er hannaður til að veita tvíhliða drifstrauma allt að 600 mA við spennu frá 4,5 V til 36 V. 
## Hver er munurinn á L293 or L293D?
### Bæði tækin eru hönnuð til að knýja framleiðsluálag eins og gengi, segulloka, DC og tvískauta stigmótora, svo og aðra mikla straum / háspennumagn í jákvæðum forritum.

# 4.5. DC motor reversing (2%)
[video](https://www.youtube.com/watch?v=ISAUjT9pMr4&ab_channel=lilice)
## Útskýrðu virkni eftirfarandi falls:
`void setMotor(int speed, boolean reverse) {
    analogWrite(enablePin, speed);
    digitalWrite(in1Pin, !reverse);
    digitalWrite(in2Pin, reverse);
}`
### þegar kallað er á þetta fall er stiltur hraði motorsinns af notenda og hvaða átt hann snýr 
## L293D er með tvo +V pinna (8 and 16), útskýrðu þá.
### þessir pinnar eru 5volt (8) og 12volt (16) og gefa frá sér það mikinn straum
