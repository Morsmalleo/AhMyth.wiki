# AhMyth Android RAT
![image](https://user-images.githubusercontent.com/64344168/159119688-419fea11-23f8-4553-857d-8eb2c9dcae63.png)
## Created by 
- [Ahmed Al 'AhMyth' Hajri](https://github.com/AhMyth)
## Maintained by 
- [Morsmalleo](https://github.com/Morsmalleo)
- [YagamiLight17](https://github.com/YagamiLight17)
#
<p align="center">

  <img width="800" src="https://user-images.githubusercontent.com/64344168/135561288-0fbcd451-ade8-4087-a4e9-2e09edf7d4ff.jpg">

</p>

#
AhMyth is a powerful open-source remote administration tool that can be used to access informational data from an android device. Through it, an attacker can access critical information such as the current geographical location of the device being attacked. In advanced use cases it can be used to hack the victim’s microphone and launch recordings, get camera snapshots and also read personal messages on the attacked device.

This tool is designed with a GUI interface which makes AhMyth one of the easiest RATs to use. With this tool, you can easily log in and gain direct control to an android device.
# AhMyth
As a remote administration tool, AhMyth has two parts which enable it to effectively perform its functions. 
- The server-side which acts like a desktop application that is built on an electron framework, which is used by the attacker as the control panel through which connections are made to the AhMyth software that is installed on the victim’s Android device. 

- The client-side of AhMyth works as the android application and can be used as a backdoor.
#
# How it works?
    For this tool to be used to carry an attack, the client-side must be installed on the targeted 
    Android device. Installations can be achieved by sending the target a link that contains the 
    malicious software. Upon successful installation and launch by the victim, the attacker will 
    be able to have a view of the victim’s device from the tool’s target menu. After this, the 
    attacker simply selects a favorable port from which an attack can be launched and begins 
    to listen on the targeted Android device.

    When deployed on a target device this tool can be used to access personal information such as 
    the victim’s passwords and call logs. The attacker can also gain access to the victim’s browser 
    cookies and know the web pages that have been visited using the device. Apart from allowing an 
    attacker to view the victim’s personal messages, AhMyth can also enable messages to be sent from 
    the victim’s Android device to another phone without the consent of the victim.
#
# Main Features:
- Multi-port Listener
- APK Payload builder W/ payload binding capabilities 
& Custom APK Permissions Selection
- Payload URL Masker

# Lab Features:
- File Manager – allows the attacker to view contents in the target device's storage.
- Access to Call Logs.
- SMS access – allows the attacker to read and send messages from the target device.
- Device GPS Location – enables the attacker to know the geographical location of the victim and also provides Longitude & Latitude.
- Backdooring original applications, also referred to as "Binding"
- Supports **Linux** & **OS X**

<p>

  <img width="600" src=https://user-images.githubusercontent.com/64344168/135562852-2c00f96f-67f2-49f4-8844-7a48512f70b4.png>

</p>

![download](https://user-images.githubusercontent.com/64344168/135561374-1cb99670-284d-4e77-92fb-0915a338181f.png)



