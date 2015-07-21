Communicating with your Arduino is mostly done through the Arduino IDE. This is how we upload sketches to the board that execute every time the board is powered on. Visit the [Arduino Software page](https://www.arduino.cc/en/main/software) and find your computer type in the list to the right of the current version of the IDE that is available. Download the zip file and unzip it to install.

Open the IDE with your Yun powered on. Click on _Tools_ and go to _Board_. Select "Arduino Yun" from the list. Still under _Tools_, go to _Port_ and select either "Arduino at (IP address)" or the "/dev/tty.usbmodem****" that reads "Arduino Yun" after it.

Now that you have the IDE setup to interact with the Yun, we need to install a library to go with the Grove Temperature/Humidity Pro sensor. 

This particular project only requires you to install one library, but there are all sorts out there that can make your life easier and your code shorter. They are also very easy to install.

This library is called "Grove_Temperature_And_Humidity_Sensor". [Go here and download the zip](https://github.com/Seeed-Studio/Grove_Temperature_And_Humidity_Sensor) by clicking the button in the bottom of the right column. Then go back to the IDE and select _Sketch_ -> _Include Library_ -> _Add .ZIP Library..._.

![arduinoideaddlibrary](https://cloud.githubusercontent.com/assets/10930201/8791625/d02eb90a-2f22-11e5-8fdf-4c7b41184cbe.png)

Select the zip file you just downloaded and then click "Choose". All done!


[<< Part 2: Connecting to WiFi ](Part-2.-Connecting-to-WiFi) - [Part 2: Final Destination >>](Part-2.-Final-Destination)