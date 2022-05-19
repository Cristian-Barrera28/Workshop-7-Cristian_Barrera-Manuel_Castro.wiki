# Workshop 7
Members:
* Manuel Castro
* Cristian Barrera

In this wiki we explain the implementation of a 2-layer controller made up of 2 Arduino UNO with a master-slave configuration, connected via I2C. The above has the function that the slave arduino periodically sends temperature data, captured by the LM35 sensor, to the master, and if the temperature is above 30°C, the master triggers a LED actuator.

![fig](https://github.com/Cristian-Barrera28/Workshop-7-Cristian_Barrera-Manuel_Castro/blob/main/arduino.png)

For this workshop we used:
* 2 arduino UNO: master-slave
* Computer; to program the arduino boards
* LM35: temperature sensor 

About the LM35 sensor, it was necessary to consult the datasheet:

LM35DZ Datasheet
## Activity Diagram

![Activity_diagram](https://github.com/Cristian-Barrera28/Workshop-7-Cristian_Barrera-Manuel_Castro/blob/main/Activity_diagram.png)

## Code Documentation

### Slave

```cpp

#include <Wire.h>

int PinEnvio = 9;
int Sensor;
float Temperatura;
float Value;

int limite = 8000;

void setup() {
  Serial.begin(9600);
  Wire.begin(PinEnvio);
}

void loop() {

  Temperatura = 0;

  for (int i = 0; i < limite; i++) {

    Sensor = analogRead(A0);

    if (Sensor > 0) {
      Temperatura = (Temperatura + Sensor);
    }
  }

  if (Temperatura > 0) {
    
    String temp = String(Temperatura, 1);

    int t = int(Temperatura * 150 * 5 / limite / 1023.0);

    Serial.println(t);

    Wire.beginTransmission(PinEnvio); // transmit to device #9
    Wire.write(t); // sends x
    Wire.endTransmission();

  }
}

```

### Master

```cpp

#include <Wire.h>
float temperature = 1.0;

void setup() {
  Wire.begin(9);
  Wire.onReceive(receiveEvent);

  pinMode(2, OUTPUT);
  Serial.begin(9600);
}

void receiveEvent(int bytes) {
  temperature = Wire.read();    // read one character from the I2C
}

void loop() {
  if (temperature >= 30) {
    digitalWrite(2, HIGH);
  } else {
    digitalWrite(2, LOW);
  }

  Serial.println(temperature);
  delay(1000);
}


```

## Testing
the implementation test is in the video, additionally we made the circuit in the tinkerCAD platform, this time, the TMP36 sensor was used. As for the simulation code in TinkerCAD, it is the same as the one used in the physical assembly, the only thing that varies is the equation to calculate the temperature. The link to access the simulation is as follows: [Workshop 7 - simulation in TinkerCAD](https://www.tinkercad.com/things/88dtOvXeGhh-workshop-7-manuel-casto-y-cristian-barrera)
## Video
