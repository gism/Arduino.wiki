# Micrófono

Para leer el valor del micro usamos la lectura analógica de arduino:
```C++
analogRead(A0)
```

## Como conectar:
VCC --> 5V
GND --> GND
 A0 --> A0


## Código ejemplo:
```C++
/* Example for MADE Arduino workshop
Please visit: made-bcn.org/arduino

How to connect:
VCC --> 5V
GND --> GND
 A0 --> A0
 
*/


const int microPin = 0;
int valMic = 0;
int valMicRef = 0;

void setup() {
  // initialize serial communication:
  Serial.begin(9600);
  pinMode(A0,INPUT);
  valMicRef = analogRead(A0);
}

void loop()
{
  valMic = analogRead(A0);    // read the micro input pin
  Serial.print("Mic: ");
  Serial.println(valMicRef - valMic); 
}
```


## Ejercicios:
### Realizar una mediana de los primeros 20 valores y usarlo como Vref:
[Que es la mediana?](http://es.wikipedia.org/wiki/Mediana_%28estad%C3%ADstica%29)

[Porque la mediana y no el promedio?](http://blog.minitab.com/blog/michelle-paret/using-the-mean-its-not-always-a-slam-dunk)

[Solución](https://github.com/gism/Arduino/tree/master/Curso%20post-introduccion/MICRO_MicroLevelMediana)

### Display en forma de barra de sonido (estilo mission impossible):
[Solución](https://github.com/gism/Arduino/blob/master/Curso%20post-introduccion/MICRO_OLED_MissionImpossible/MICRO_OLED_MissionImpossible.ino)

### Hacer un display de sonido en form pulsometro de hospital
[Solución](https://github.com/gism/Arduino/blob/master/Curso%20post-introduccion/MICRO_OLED_Pulso/MICRO_OLED_Pulso.ino)

### Hacer una alarma de sonido:
[Solución](https://github.com/gism/Arduino/blob/master/Curso%20post-introduccion/MICRO_OLED_SoundAlarm/MICRO_OLED_SoundAlarm.ino)


### **Bonus:** Representar el espectro a tiempo real:
[Solución](https://github.com/gism/Arduino/tree/master/Curso%20post-introduccion/MICRO_OLED_FFT/FHT_128_channel_analyser)

[<<< Volver](https://github.com/gism/Arduino/wiki/Curso-post-Introduccion)