# RTC (Real time clock):
Un Reloj en tiempo real(en inglés, real-time clock, RTC) es un reloj de un ordenador, incluido en un circuito integrado, que mantiene la hora actual.

### El hardware:
[Datasheet](http://datasheets.maximintegrated.com/en/ds/DS1307.pdf)

### Libreria:
[Adafruit](https://github.com/adafruit/RTClib)

## Como conectar:
![Schem RTC](https://importhack.files.wordpress.com/2015/02/schem_rtc.png?w=450)


```C++
// Date and time functions using a DS1307 RTC connected via I2C and Wire lib

// VCC to 5v
// SDA to A4
// SCL to A5

#include <Wire.h>
#include "RTClib.h"

RTC_DS1307 RTC;

void setup () {
    Serial.begin(57600);
    Wire.begin();
    RTC.begin();
 
  if (! RTC.isrunning()) {
    Serial.println("RTC is NOT running!");
    // following line sets the RTC to the date & time this sketch was compiled
    RTC.adjust(DateTime(__DATE__, __TIME__));
  }
 
}
 
void loop () {
    DateTime now = RTC.now();
 
    Serial.print(now.year(), DEC);
    Serial.print('/');
    Serial.print(now.month(), DEC);
    Serial.print('/');
    Serial.print(now.day(), DEC);
    Serial.print(' ');
    Serial.print(now.hour(), DEC);
    Serial.print(':');
    Serial.print(now.minute(), DEC);
    Serial.print(':');
    Serial.print(now.second(), DEC);
    Serial.println();
 
    Serial.println();
    delay(3000);
}
```

[Cómo sería el mismo código sin librerías](https://github.com/gism/Arduino/blob/master/Curso%20post-introduccion/RTC_DS1307_HC/RTC_DS1307_HC.ino)

# Ejercicios:
### Reloj digital en la pantalla:
[Solución](https://github.com/gism/Arduino/blob/master/Curso%20post-introduccion/RTC_OLED_DS1307_Lib/RTC_OLED_DS1307_Lib.ino)

### Reloj analogico:
[Solución](https://github.com/gism/Arduino/blob/master/Curso%20post-introduccion/RTC_OLED_DS1307_AnalogClock/RTC_OLED_DS1307_AnalogClock.ino)

### Mostrar 2 zonas horarias (Barcelona + NY):
[Solución](https://github.com/gism/Arduino/blob/master/Curso%20post-introduccion/RTC_OLED_DS1307_AnalogClock_NYC/RTC_OLED_DS1307_AnalogClock_NYC.ino)

### Hacer un relog bonito customizado:
[Solución](https://github.com/gism/Arduino/blob/master/Curso%20post-introduccion/RTC_OLED_DS1307_FancyAnalogClock/RTC_OLED_DS1307_FancyAnalogClock.ino)


[<<< Volver](https://github.com/gism/Arduino/wiki/Curso-post-Introduccion)