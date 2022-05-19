# Workshop 7
Members:
* Manuel Castro
* Cristian Barrera

In this wiki we explain the implementation of a 2-layer controller made up of 2 Arduino UNO with a master-slave configuration, connected via I2C. The above has the function that the slave arduino periodically sends temperature data, captured by the LM35 sensor, to the master, and if the temperature is above 30°C, the master triggers a LED actuator.

![fig](https://github.com/Cristian-Barrera28/Workshop-7-Cristian_Barrera-Manuel_Castro/blob/main/arduino.png)

For this workshop we used:
* 2 arduino UNO: master-slave
* Computer; to program the arduino boards
* LM35: temperature sensor which gives analog output

About the LM35 sensor, it was necessary to consult the datasheet:

![lm35](https://github.com/Cristian-Barrera28/Workshop-7-Cristian_Barrera-Manuel_Castro/blob/main/lm35.png)

taken from: [LM35DZ Datasheet](https://html.alldatasheet.com/html-pdf/517588/TI1/LM35/165/3/LM35.html)
## Activity Diagram

![Activity_diagram](https://github.com/Cristian-Barrera28/Workshop-7-Cristian_Barrera-Manuel_Castro/blob/main/Activity_diagram.png)

## Code Documentation

The documentation of the code is in the comments inside the code. In short, the slave reads the data from the sensor and converts it to celsius.

### Slave

```cpp
// Library that allows communication by I2C
#include <Wire.h>

// Variables
int PinEnvio = 9; 
int Sensor; // Variable for the analog input pin
float Temperatura;
float Value;

int limite = 8000; // limits the records to 8000 then calculate the average

void setup() {
  Serial.begin(9600); // Start serial for output
  Wire.begin(PinEnvio); // Join i2c bus with address #9
}

void loop() {

  Temperatura = 0;

// Calculate the temperature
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

    Wire.beginTransmission(PinEnvio); // Transmit to device #9
    Wire.write(t); // sends x
    Wire.endTransmission(); // Stop transmitting

  }
}

```
The master receives the temperature and checks whether it exceeds 30°C or not, and in this way turns the LED on or off.

### Master

```cpp

// Library that allows communication by I2C
#include <Wire.h>

float temperature = 1.0;

void setup() {
  Wire.begin(9); // Join i2c bus with address #9
  Wire.onReceive(receiveEvent); // Register event

  pinMode(2, OUTPUT); // Pin 2 as OUTPUT for LED
  Serial.begin(9600);
}

void receiveEvent(int bytes) {
  temperature = Wire.read();    // read one character from the I2C
}

void loop() {

// Condition for turning on or turning off the LED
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

