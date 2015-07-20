The Yun is unique from many other Arduino boards because it uses an SD card to boot from. The Yun uses [OpenWRT](https://openwrt.org/) to run it's Linux side and manage WiFi.

Plug your micro SD card into the SD card adapter and plug it into your computer. Make sure that your card is formatted to a FAT (not FAT 32) file system. This can be done from [Disk Utility in Mac OSX](http://www.ehow.com/how_4794433_format-sd-card-mac.html) or from [the Computer window on Windows.](http://www.wikihow.com/Format-an-SD-Card#Format_on_Windows_sub)

While your card is reformatting, you can download the latest OpenWRT image for the Yun on [the Arduino Software page.](http://arduino.cc/en/Main/Software#toc8) Towards the bottom of the page, under "Other Software", you will see the latest OpenWRT image. Click on it and follow the prompts to download it.

![openwrt](https://cloud.githubusercontent.com/assets/10930201/8785751/77bee82c-2eef-11e5-87a3-33590ecc270c.png)

Once your SD card is done formatting and OpenWRT has downloaded, drag the OpenWRT zip file to your SD card and power up the Yun.

[<< Part 2: A Wii Balance Board Scale](Part-2.-Wii-Balance-Board-Scale) - [Part 2: Reading the Scale >>](Part-2.-Reading-the-Scale)