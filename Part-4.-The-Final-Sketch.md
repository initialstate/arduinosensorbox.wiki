The final sketch that puts everything together is called yunsensorbox.ino and can be found here:
_https://github.com/InitialState/arduinosensorbox/blob/master/yunsensorbox.ino_

**Make sure to replace Your_Access_Key on line 26 with your specific access key.**

Everything that you might need to change can be found in lines 7-36:

```arduino
// Temperature/Humidity Sensor
#define DHTPIN 2
#define DHTTYPE DHT22
DHT dht(DHTPIN, DHTTYPE);

// Light Sensor
int lightPin = 0;

// Motion Sensor
int motionPin = 3;

////////////////////////////
// Initial State Streamer //
////////////////////////////
// URL to IS Bucket API
String ISBucketURL = "https://groker.initialstate.com/api/buckets";
// URL to IS Event API
String ISEventURL = "https://groker.initialstate.com/api/events";
// Access key (the one you find in your account settings):
String accessKey = "Your_Access_Key";
// Bucket key (hidden reference to your bucket that allows appending):
String bucketKey = "yun_sensor_box";
// Bucket name (name your data will be associated with in Initial State):
String bucketName = ":house_with_garden: Yun Sensor Box";
// How many signals are in your stream? You can have as few or as many as you want
const int NUM_SIGNALS = 6;
// What are the names of your signals (i.e. "Temperature", "Humidity", etc.)
String signalName[NUM_SIGNALS] = {":sweat_drops: Humidity", ":sunny: Temperature", ":fire: Heat Index", ":bulb: Light", ":wave: Motion", ":bangbang: How Am I Feeling?"};
// This array is to store our signal data later
String signalData[NUM_SIGNALS];
```

Beneath each respective sensor section you can specify which pin on the Yun you are using. For the temperature sensor, you also need to say which sensor you are using (the Pro is DHT22).

In the Initial State Streamer section the only thing you immediately need to change is accessKey. If you want to stream more or less information or change signal names/emojis, you can set that here too.

Before we run the sketch, let's go through what it is going to do.
* At the beginning of the sketch we are going to create a data bucket for our event streams. We will see "Posting Bucket!" printed to the serial monitor.
* The sketch will wait 2 seconds and begin taking sensor data. It will take data from all three sensors before moving on to post that data.
* Each event stream will be posted one at a time (because of length cap issues over WiFi). You will see "Sending event stream #" followed by the event stream number and data printed to the serial monitor.
* A new batch of 6 events will be sent every minute to your Initial State account

> Note: For initial testing purposes you may want to decrease the delay interval from 41000 to something more like 2-3000 on line 72

Upload the sketch to start your sensor stream!

> Note: If your sketch only starts once you open the Serial Monitor you can fix it by removing any lines with the word "Serial" from the sketch. Of course, this also takes away the ability to debug the sketch. The Yun's Bridge allows us to access another debugging library, however, called the [Console](https://www.arduino.cc/en/Tutorial/ConsoleRead). To use the Console, place **#include <Console.h>** at the top of your sketch with the other #include statements, where the script says **Serial.begin(9600);** you will instead say **Bridge.begin();** and then **Console.begin();** right below it. Then just change "Serial" to "Console" anywhere else. _You must be connected to the Port "Arduino at [IPADDRESS]" to see outputs to the Serial Monitor._

[<< Part 4: Initial State](Part-4.-Initial-State) - [Part 4: Your Personal Dashboard >>](Part-4.-Your-Personal-Dashboard)