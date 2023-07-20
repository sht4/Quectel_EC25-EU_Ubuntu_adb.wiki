Welcome to the Quectel_EC25-EU_Ubuntu_adb wiki!

---


I wanted to configure Quectel EC25-EC with my Ubuntu laptop and Mini PCI-E to USB [adapter](https://github.com/sht4/Quectel_EC25-EU_Ubuntu_adb/blob/main/res/1.jpeg). As a first step was configuring driver with 2 files. 

The first one is `51-android.rules`:

`/etc/udev/rules.d/51-android.rules`

The content of this file is listed below:

![alt text](https://github.com/sht4/Quectel_EC25-EU_Ubuntu_adb/blob/main/res/2.jpg)

The second one is `adb_usb.ini`:

`/home/your_user/.android/adb_usb.ini`

![alt text](https://github.com/sht4/Quectel_EC25-EU_Ubuntu_adb/blob/main/res/3.jpg)
