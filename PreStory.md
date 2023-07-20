## Describing my unsuccessful attempts of getting into Quectel EC25-EU adb mode.


---
All manipulations were done under: 
- HW: Dell XPS 13
- OS: Ubuntu 22.04.1 LTS
- Kernel: 5.19.0-46-generic
---

**_Step 1_**
 
I wanted to configure Quectel EC25-EC module with my laptop and Mini PCI-E to USB [adapter](https://github.com/sht4/Quectel_EC25-EU_Ubuntu_adb/blob/main/res/1.jpeg). As a first step was configuring driver with 2 files. 

The first one is `51-android.rules`:

`/etc/udev/rules.d/51-android.rules`


![alt text](https://github.com/sht4/Quectel_EC25-EU_Ubuntu_adb/blob/main/res/2.jpg)

The second one is `adb_usb.ini`:

`/home/your_user/.android/adb_usb.ini`

![alt text](https://github.com/sht4/Quectel_EC25-EU_Ubuntu_adb/blob/main/res/3.jpg)

**_Step 2_**

Then I tried to find any adb devices with command `$ adb devices`:

![alt text](https://github.com/sht4/Quectel_EC25-EU_Ubuntu_adb/blob/main/res/4.jpg)

