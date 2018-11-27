We want to stream all of our sensor data to a cloud service and have that service turn our data into a nice dashboard that we can access from our laptop or mobile device. Our data needs a destination. We will use Initial State as that destination.

### Step 1: Register for Initial State Account
Go to [https://api.init.st/auth/#/register/](https://api.init.st/auth/#/register/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Arduino%20Sensor%20Box%20-%20%5BSU%5D%20-%20sign%20up) and create a new account.

### Step 2: Access Keys
We need a way to associate the data we're going to send with your account. Initial State does this with access keys.

Go to your Initial State account in your web browser, click on your username in the top right, then go to “my account”, you will find your access key at the bottom of the page under “Streaming Access Keys”.

![Access Keys](https://github.com/InitialState/beerfridge/wiki/img/access-keys.png)

Every time you create a data stream, that access key will direct that data stream to your account (so don’t share your key with anyone).

Copy this key because we need it for our test and our final script.

### Step 3: Run the Example
Run the test sketch to make sure we can create a data stream to your Initial State account. **Replace Your_Access_Key on line 14 with your access key** and run the following:
https://github.com/InitialState/arduino_streamers/blob/master/arduinoyunstream.ino

### Step 4: Profit
Go back to your Initial State account in your web browser. A new data bucket called “Arduino Stream” should have shown up on the left in your log shelf (you may have to refresh the page). Click on this bucket and then click on the Waves icon to view the test data.

![arduinostreamscreenie](https://cloud.githubusercontent.com/assets/10930201/8805073/e7bdcc24-2f94-11e5-84dc-3925df92426e.png)

You will want to step through the Waves tutorial to familiarize yourself with how to use this data visualization tool. Next, view the data in Tiles to see this same data in dashboard form. 

![arduinostreamtilesscreenie](https://cloud.githubusercontent.com/assets/10930201/8805132/402719e2-2f95-11e5-8ec3-98610d7de5b5.png)

You are now ready to start streaming real data from your sensor box.

[<< Part 4: Putting it All Together](Part-4.-Putting-it-All-Together) - [Part 4: The Final Sketch >>](Part-4.-The-Final-Sketch)