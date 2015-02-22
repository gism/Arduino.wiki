# Sonar (sensor de distancia):

### Como conectar:
![Sonar Schem](https://importhack.files.wordpress.com/2015/02/schem_sonar.png?w=450)

```C++
//Adapted from David A. Mellis' code for Ping sensor
const int trigPin = 7;
const int echoPin = 8;

void setup() {
  // initialize serial communication:
  Serial.begin(9600);
  pinMode(trigPin,OUTPUT);
  pinMode(echoPin,INPUT);
}

void loop()
{
  long duration, inches, cm;

  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(5);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  
  Serial.println(duration);
  
  delay(100);
}
```

# Ejercicios:
### Obtener distancia del echo:
[Solución](https://github.com/gism/Arduino/blob/master/Curso%20post-introduccion/SONAR_mm_and_in/SONAR_mm_and_in.inoo)

### Display proximidad:
[Solución](https://github.com/gism/Arduino/blob/master/Curso%20post-introduccion/SONAR_LEDS/SONAR_LEDS.ino)

### Alarma proximidad:
[Solución](https://github.com/gism/Arduino/tree/master/Curso%20post-introduccion/SONAR_LEDS_Alarm)


[<<< Volver](https://github.com/gism/Arduino/wiki/Curso-post-Introduccion)
