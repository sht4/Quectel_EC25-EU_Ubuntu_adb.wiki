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

**_Step 3_**

Checking EC25-EU module recognition by kernel:
- plug in your module;
- wait a bit, then type in `lsudb`, until you can see

`Bus 001 Device 062: ID 2c7c:0125 Quectel Wireless Solutions Co., Ltd. EC25 LTE modem`
- type in `sudo dmesg` and try to find down below info:
<details>

```
[259288.882333] pci_bus 0000:3b: Allocating resources
[259300.437307] usb 1-9: new high-speed USB device number 63 using xhci_hcd
[259300.595383] usb 1-9: New USB device found, idVendor=2c7c, idProduct=0125, bcdDevice= 3.18
[259300.595400] usb 1-9: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[259300.595406] usb 1-9: Product: Android
[259300.595411] usb 1-9: Manufacturer: Android
[259300.602085] option 1-9:1.0: GSM modem (1-port) converter detected
[259300.602471] usb 1-9: GSM modem (1-port) converter now attached to ttyUSB0
[259300.603157] option 1-9:1.1: GSM modem (1-port) converter detected
[259300.603488] usb 1-9: GSM modem (1-port) converter now attached to ttyUSB1
[259300.604204] option 1-9:1.2: GSM modem (1-port) converter detected
[259300.604537] usb 1-9: GSM modem (1-port) converter now attached to ttyUSB2
[259300.605329] option 1-9:1.3: GSM modem (1-port) converter detected
[259300.605650] usb 1-9: GSM modem (1-port) converter now attached to ttyUSB3
[259300.606969] qmi_wwan 1-9:1.4: cdc-wdm0: USB WDM device
[259300.607985] qmi_wwan 1-9:1.4 wwan0: register 'qmi_wwan' at usb-0000:00:14.0-9, WWAN/QMI device, 52:51:fe:c7:15:90

```
</details>

As it told in example by [bacnh85](https://github.com/bacnh85/Quectel_Linux_ADB_Troubleshooting/tree/master#feature) about `sudo dmesg`, it has allready five ttyUSB0-4 devices, but my kernel could recognise only four of them ttyUSB0-3. So the main mistake I should find from this moment. But the example above have all advices for different version of kernel.

- type in `sudo cat /sys/kernel/debug/usb/devices` and you will see next info:
<details>

```
T:  Bus=01 Lev=01 Prnt=01 Port=08 Cnt=03 Dev#= 63 Spd=480  MxCh= 0
D:  Ver= 2.00 Cls=ef(misc ) Sub=02 Prot=01 MxPS=64 #Cfgs=  1
P:  Vendor=2c7c ProdID=0125 Rev= 3.18
S:  Manufacturer=Android
S:  Product=Android
C:* #Ifs= 5 Cfg#= 1 Atr=a0 MxPwr=500mA
I:* If#= 0 Alt= 0 #EPs= 2 Cls=ff(vend.) Sub=ff Prot=ff Driver=option
E:  Ad=81(I) Atr=02(Bulk) MxPS= 512 Ivl=0ms
E:  Ad=01(O) Atr=02(Bulk) MxPS= 512 Ivl=0ms
I:* If#= 1 Alt= 0 #EPs= 3 Cls=ff(vend.) Sub=00 Prot=00 Driver=option
E:  Ad=83(I) Atr=03(Int.) MxPS=  10 Ivl=32ms
E:  Ad=82(I) Atr=02(Bulk) MxPS= 512 Ivl=0ms
E:  Ad=02(O) Atr=02(Bulk) MxPS= 512 Ivl=0ms
I:* If#= 2 Alt= 0 #EPs= 3 Cls=ff(vend.) Sub=00 Prot=00 Driver=option
E:  Ad=85(I) Atr=03(Int.) MxPS=  10 Ivl=32ms
E:  Ad=84(I) Atr=02(Bulk) MxPS= 512 Ivl=0ms
E:  Ad=03(O) Atr=02(Bulk) MxPS= 512 Ivl=0ms
I:* If#= 3 Alt= 0 #EPs= 3 Cls=ff(vend.) Sub=00 Prot=00 Driver=option
E:  Ad=87(I) Atr=03(Int.) MxPS=  10 Ivl=32ms
E:  Ad=86(I) Atr=02(Bulk) MxPS= 512 Ivl=0ms
E:  Ad=04(O) Atr=02(Bulk) MxPS= 512 Ivl=0ms
I:* If#= 4 Alt= 0 #EPs= 3 Cls=ff(vend.) Sub=ff Prot=ff Driver=qmi_wwan
E:  Ad=89(I) Atr=03(Int.) MxPS=   8 Ivl=32ms
E:  Ad=88(I) Atr=02(Bulk) MxPS= 512 Ivl=0ms
E:  Ad=05(O) Atr=02(Bulk) MxPS= 512 Ivl=0ms

```

</details>

- after that type in `sudo ls -la /sys/bus/usb/drivers/option/` and wait till next info will appear:

<details>

```
total 0
drwxr-xr-x  2 root root    0 Jul 20 23:06 .
drwxr-xr-x 14 root root    0 Jul 20 16:41 ..
lrwxrwxrwx  1 root root    0 Jul 20 23:06 1-9:1.0 -> ../../../../devices/pci0000:00/0000:00:14.0/usb1/1-9/1-9:1.0
lrwxrwxrwx  1 root root    0 Jul 20 23:06 1-9:1.1 -> ../../../../devices/pci0000:00/0000:00:14.0/usb1/1-9/1-9:1.1
lrwxrwxrwx  1 root root    0 Jul 20 23:06 1-9:1.2 -> ../../../../devices/pci0000:00/0000:00:14.0/usb1/1-9/1-9:1.2
lrwxrwxrwx  1 root root    0 Jul 20 23:06 1-9:1.3 -> ../../../../devices/pci0000:00/0000:00:14.0/usb1/1-9/1-9:1.3
--w-------  1 root root 4096 Jul 20 23:06 bind
lrwxrwxrwx  1 root root    0 Jul 20 23:06 module -> ../../../../module/usbserial
--w-------  1 root root 4096 Jul 20 23:06 uevent
--w-------  1 root root 4096 Jul 20 23:06 unbind

```
</details>

