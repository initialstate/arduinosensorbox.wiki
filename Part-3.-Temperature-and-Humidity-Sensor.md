![arduinoyuntempsensor](https://cloud.githubusercontent.com/assets/10930201/8793124/8e855d6e-2f37-11e5-8674-5386a7efc721.jpg)

We already installed the temperature/humidity sensor library. It actually contains a test script called DHTtester that you can find under _File_ -> _Examples_ in the IDE. Or you can copy it from here:

_https://github.com/InitialState/arduinosensorbox/blob/master/DHTtester.ino_

```arduino
// Example testing sketch for various DHT humidity/temperature sensors
// Written by ladyada, public domain

#include "DHT.h"

#define DHTPIN 2     // what pin we're connected to

// Uncomment whatever type you're using!
//#define DHTTYPE DHT11   // DHT 11
#define DHTTYPE DHT22   // DHT 22  (AM2302)
//#define DHTTYPE DHT21   // DHT 21 (AM2301)

// Initialize DHT sensor.
// Note that older versions of this library took an optional third parameter to
// tweak the timings for faster processors.  This parameter is no longer needed
// as the current DHT reading algorithm adjusts itself to work on faster procs.
DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(9600);
  Serial.println("DHTxx test!");

  dht.begin();
}

void loop() {
  // Wait a few seconds between measurements.
  delay(2000);

  // Reading temperature or humidity takes about 250 milliseconds!
  // Sensor readings may also be up to 2 seconds 'old' (its a very slow sensor)
  float h = dht.readHumidity();
  // Read temperature as Celsius (the default)
  float t = dht.readTemperature();
  // Read temperature as Fahrenheit (isFahrenheit = true)
  float f = dht.readTemperature(true);

  // Check if any reads failed and exit early (to try again).
  if (isnan(h) || isnan(t) || isnan(f)) {
    Serial.println("Failed to read from DHT sensor!");
    return;
  }

  // Compute heat index in Fahrenheit (the default)
  float hif = dht.computeHeatIndex(f, h);
  // Compute heat index in Celsius (isFahreheit = false)
  float hic = dht.computeHeatIndex(t, h, false);

  Serial.print("Humidity: ");
  Serial.print(h);
  Serial.print(" %\t");
  Serial.print("Temperature: ");
  Serial.print(t);
  Serial.print(" *C ");
  Serial.print(f);
  Serial.print(" *F\t");
  Serial.print("Heat index: ");
  Serial.print(hic);
  Serial.print(" *C ");
  Serial.print(hif);
  Serial.println(" *F");
}
```

Just create a new sketch and upload this to your Yun. Click on the Serial Monitor once it's finished to see the temperature, humidity and heat index print to the screen.

![arduinotempserial](https://cloud.githubusercontent.com/assets/10930201/8793271/0677328c-2f3a-11e5-87b6-8dcd7f4c4793.png)

Once you know the sensor is working, you can move on to testing the next one!
 
[<< Part 3: Wiring the Circuits](Part-3.-Wiring-the-Circuits) - [Part 3: PIR Motion Sensor >>](Part-3.-PIR-Motion-Sensor)