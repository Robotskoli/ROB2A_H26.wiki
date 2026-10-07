**Mótor, gírar, skynjarar og kraftar**

Verkefnið er próf sem þið takið (skriflegt), tími áætlaður er 1 vika þar sem kennari leggur til efni sem fjallar um:
1. DC Vex mórora
1. Gíra og hlutföll
1. Krafta sem verka á vélmenni

Mætið í alla tíma með skriffæri (rúðustrikuð blöð og blýant), takið niður glósur (innlögn kennara) og reiknið dæmi sem kennari gefur
á töflu.  Þið megið nýta ykkur glósunar í prófi sem gildir 35%.

Lesefnið er hér fyrir próf:
1. [Brain](https://kb.vex.com/hc/en-us/articles/360035953631-V5-Robot-Brain-Overview)
1. [DC Vex mótor](https://kb.vex.com/hc/en-us/articles/360035591332-V5-Motor-Overview)
1. [Gírar og hlutföll](https://kb.vex.com/hc/en-us/articles/360035590932-Using-Gear-Ratios-with-the-V5-Motor)
1. Krafta sem verka á vélmenni, efni frá kennara (glósur)
1. [Skynjarar V5](https://kb.vex.com/hc/en-us/articles/4401967256596-Overview-of-the-VEX-V5-Sensors)
1. [Skynjarar almennt um 3.wire](https://kb.vex.com/hc/en-us/articles/4402846880788-Using-3-Wire-Digital-In-Digital-Out-Devices)
1. [Línu skynjari](https://kb.vex.com/hc/en-us/articles/360039287611-Using-the-V5-3-Wire-Line-Tracker)
1. [Ljós skynjari](https://kb.vex.com/hc/en-us/articles/360039338891-Using-the-V5-3-Wire-Light-Sensor)
1. [Sónar](https://kb.vex.com/hc/en-us/articles/360038608771-Using-the-V5-3-Wire-UltraSonic-Range-Finder)
1. [Rofi](https://kb.vex.com/hc/en-us/articles/360038026831-Using-the-V5-3-Wire-Bumper-Switch-v2-Limit-Switch)
1. [Potentiometer](https://kb.vex.com/hc/en-us/articles/360039090591-Using-the-V5-3-Wire-Potentiometer)
1. [Rafhlöður](https://kb.vex.com/hc/en-us/articles/360035589732-V5-Battery-Overview)
1. [Klasasafn Vex v5 C++](https://api.vex.com/v5/home/cpp/index.html)

### Vísindaleg afðerð.
1. Skilgreinið verkefnið / vandamálið /þrautina
> Gera lýsingu og eða teikna mynd af verkefninu
1. Finna mögulegar lausnir (hugflæði/brainstorm) skráið þær niður og veljið bestu mögulegu lausn.
1. Skráið niður alla útreikninga og teikningar af lausn
1. Skrá allar auðlindir þ.e mótora og skynjara sem þarf (taka mynd af vélmenni)
1. Gerið sudo code og flæðirit
1. Skráið niður öll föll og aðgerðir sem þarf.
1. Kóða og prófa föll og aðgerðir hverja fyrir sig
1. Kóða og prófa vélmennið með öllu.
1. Klára skýrslu með öllu ofangreindu og myndband

#### Brain samantekt
1. Prentar á skjá uppl um stöðu og gildi skynjara
1. Teiknar á skjá hluti t.d kassa og hringi
1. Tengingar Rj10 smartport (4 vírar) 21 stk fyrir mótora og skynjara ,  8 þriggja víra tengi fyrir skynjara o.fl t.d led
1. Sýnir upplýsingar um mótora án forritunar þ.e afl , tork og orkunotkun
1. Er með tengi fyrir sd kort sem hægt er að skrifa í uppl. frá skynjurum (Nota svo Ai til að greina innihald)

#### Mótor samantekt
1. Afl 11wött
1. Gírhlutföll eru 36:1  100rpm, 18:1 200 rpm og 6:1 1600 rmp (rpm) snúningar á mínútu
1. Er með varnir gegn álagi
1. gefur uppl. um hita á mótor, straum, afl, tork og fj snúninga

#### Vision
1. Skynjað hluti
1. Tekið mynd af hlut
1. Talið fjölda hluta
1. mælt hæð,breidd miðju x (lárétt) miðju y (lóðrétt) og stefnu í hlut (angle)
1. Tengist wifi
1. getur greint 7 liti
1. 2,3 eða 4 litasamsetningar af 7 litum

#### Optical sensor
1. Skynjar birtu, liti og fjarlægð

#### Distance sensor
1. Skynjar fjarlægð
1. Skynjar stærð afstætt þ.e lítill, meðal og stór hlutur

#### Inertial sensor (Hröðun og gíro)
1. Skynjar hröðun í x,y og z ás 

#### Rotational sensor
1. Skynjar fjölda snúninga

#### Line sensor
1. Skynjar infrarautt ljós
1. Sendir frá sér infrarauttljós og les endurvarpið
1. Ljóst yfirborð endurkastar meira en dökkt þannig þekkir hann mun á dökkri línu og ljósuyfirborði

#### light sensor
1. Skynjar ljósmagn (photo resistor)
1. Því meira ljósmagn því meiri viðnám og minni spenna 
1. Er analog þ.e les spennu 0 til 5V  spennu er breytt í %
1. Setja þarf þröskuld svo skynjarinn þekki mun á ljósu og dökku í því umhverfi sem hann er, finna minnsta ljósmagn og hæsta leggja saman og deila með 2

#### Sónar (rangeFinder)
1. Skynjar vegalengd
1. Sendir frá sér hátíðni hljóð og tekur tíman sem það tekur að fá endurkast , þekkir hljóðhraða 343m/s margfaldar það með tímanum
sem það tekur að fá endurkast deilt með 2

#### rofar (pushbutton)
1. skynjar on og off 1,0 eða true,false
1. Notað til að byrja eða stoppa líka t.d sem neyðarrofi
1. Nota til að skynja t.d árekstur eða snertingu

#### Potentiometer (stillanlegt viðnám)
1. notað til að skynja stöðu á t.d armi
1. virkni er 0 til 265 °

#### Rafhlaða
1. Efnasamsetning LFP eða LiFePO4
1. Orkurýmd 12,8 Wh


