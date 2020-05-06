###     [1] Skoðaðu Vélbúnaður og blink: Ladyada´s lesson 0-3 svaraðu eftirfarandi spurningum: (4%)
    I.  Hvað er þetta á Arduino og hlutverk þess (sjá mynd)? 
        * 55V POWER SUPPLY

    II. Að hvaða leyti er gagnapinni 13 sérstakur í Arduino Uno? 
        * LED

    III.Hver er munurinn á digtial og analog input pinnum? 
        * ANALOG ER HÆGAR OG SEGIR SVONA SIRKA HVAÐ ER MYKIÐ VOLT Í PINNANUM
        * DIGITAL ER HRAÐAR OG SEGIR NÁKVÆMAR UPPLISINGAR UM HVERSU MÖRG VOLT ERU Í PINNA

    IV. Hjá sumum digital pinnum er tilda merki (~) fyrir PWM. Hvað er e. Pulse Width Modulation (PWM) og fyrir hvað er það notað?
        BREYTIR DIGITAL YFIR Í ANALOG - OFTAST NOTAF FYRIR LED BYRTU (BRIGHTNESS)

###     [2] Pushbutton (Digital Input) í TinkerCad Projects (4%)
    I.  Hverju myndi það breyta ef við myndum tengja viðnám fyrir hnappinn í 5V í staðinn fyrir jörð (GND)? 
        LED ljós væri alltaf í gangi. 

    II. Afhverju þarf pinni 2 að vera tengdur við jörð?
        betri tenging

    III.Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt.
[tinkercad linkur fyrir spurningu 2](https://www.tinkercad.com/things/4ybR5Ebskrd)

###     [3] Potentiometer (Analog Input) í TinkerCad Projects (4%)
    I. Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?
        * it uses the analog voltage to charge up an internal capacitor and then measure the time it takes to discharge across an internal resistor. The microcontroller monitors the number of clock cycles that pass before the capacitor is discharged. This number of cycles is the number that is returned once the ADC is complete.
        The ADC reports a ratiometric value. This means that the ADC assumes 5V is 1023 and anything less than 5V will be a ratio between 5V and 1023.

    II. Hvað gerist ef við tengjum digital skynjara við analog pinna?
        virkar ekki eins vel,
[tinkercad linkur fyrir spurningu 3]( https://www.tinkercad.com/things/7byRXqYA8WV )
###     [4] Using the Serial Monitor í TinkerCad Projects (4%)
    I.  Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?
        * "9600 baud" means that the serial port is capable of transferring a maximum of 9600 bits per second
        ef þu breytir 9600 í t.d. 300 þá sendir arduinoið data miklu hægar og ef þu breytir því í 57600 eða eitthvað þá sendir arduinoið data hraðar
[tinkercad linkur fyrir spurningu 4](https://www.tinkercad.com/things/4ybR5Ebskrd)

###     [5] Photoresistor (Analog Input) í TinkerCad Projects (4%)
    I.  Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?
    (analogWrite(9, map(sensorValue, 0, 1023, 0, 255));)
        * analogue -> digital converter 0-1013 er 10 bit
        og 0-255 pwm timer analogwrite er 8 bit
[tinkercad linkur fyrir spurningu 5]( https://www.tinkercad.com/things/56BRsvZuLAc )
###     [6] Ultrasonic Distance Sensor í TinkerCad Projects (5%)
    I.  Breyttu kóðanum þannig að hann vinnur eingöngu með sentimetra.


    II. Hvað gerir timeout í eftirfarandi falli? pulseIn(pin, value, timeout);
        * Returns the length of the pulse in microseconds or gives up and returns 0 if no complete pulse was received within the timeout.
[tinkercad linkur fyrir spurningu 6](https://www.tinkercad.com/things/4ybR5Ebskrd)
###     [7] Project 6: Light Theremin (hátalari og ljósviðnám) í TinkerCad Projects (5%)
    I.  Hvað er verkhlutfall (e. duty cycle) og hvernig tengist það tíðni (e. frequency)?
        * The ratio τo/τc is called the duty cycle of the square wave pulses. The effective DC voltage supplied to the load is controlled by adjusting the duty cycle. 2 Using PWM on an Arduino. An Arduino Uno has 14 digital input/output (I/O) pins1.

    II. Tíðni (e. frequnzy) er mæld í Hertz (Hz). Útskýrðu hvernig það er gert.
        * Htime = pulseIn(8,HIGH); Ltime = pulseIn(8, LOW); The given function measures the time for which High or Low level is present at PIN8 of Uno. So in a single cycle of wave, we will have the duration for the positive and negative levels in Micro seconds.
        ps. eg held að pwm frequencyið er 490hz
[tinkercad linkur fyrir spurningu 7](https://www.tinkercad.com/things/4ybR5Ebskrd)


_Pall Runar_