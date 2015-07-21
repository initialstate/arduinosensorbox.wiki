![arduinoyunmotionsensor](https://cloud.githubusercontent.com/assets/10930201/8801545/2f3c9058-2f81-11e5-9865-8c0ee9d010e2.jpg)

Now let's test the motion sensor. It goes HIGH if motion is detected.

You'll find the test script here:
_https://github.com/InitialState/arduinosensorbox/blob/master/motiontester.ino_

```arduino
#define PIR_MOTION_SENSOR 3//Use pin 3 to receive the signal from the module 

void setup()
{
	Serial.begin(9600);
	pinMode(PIR_MOTION_SENSOR, INPUT);
}

void loop() 
{
	int sensorValue = digitalRead(PIR_MOTION_SENSOR);

	if(sensorValue==HIGH)//if it detects moving people
		Serial.println("Motion Detected");
	else
		Serial.println("No Movement");
}

```

Open the serial monitor and start waving your hand in front of the sensor to test if it's working. It claims to have 120 degrees of detection - see if that's true!
    
[<< Part 3: Temperature and Humidity Sensor](Part-3.-Temperature-and-Humidity-Sensor) - [Part 3: Light Sensor >>](Part-3.-Light-Sensor)