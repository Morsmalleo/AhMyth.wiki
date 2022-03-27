# APK Builder
### 🐞 Standalone Payload
The process of building a standalone AhMyth Android payload is very easy! 

To build a standalone AhMyth Android payload, all you need to do is the following;

1. Launch AhMyth

2. Click the *"APK Builder"* Tab

3. Type your IP address into the *Server IP* box 

4. Type your Port number into the *Server Port*  Box
- Choose any port number between *1024*  &  *65535*

5. Click the Red *"Build"*  Button

If you face problems while building then consult the [TROUBLESHOOT](https://GitHub.com/Morsmalleo/AhMyth/blob/master/TROUBLESHOOT.md) file 
#
### 🪲 Bind Payload
This process is also quite easy, it requires a few extra steps compared to building a Standalone Payload, but this building method allows you to bind an AhMyth payload with an original APK file in attempts to avoid detection from the Human Eye.

1. in the *"APK Builder"*  Tab, click the *"Bind with another APK"*  Check box

2. Click the black *"Browse APK"*  button and browse for the original APK you want to bind with

3. Type your IP address into the *Server IP*  box

4. Type your Port number into the *Server Port*  Box

5. Choose a Binding Method, you can choose from two binding methods
- On Boot = Requires restart in order to establish a connection upon the infected APK being opened (This method is Stable)
- On Launch = Establishes connection upon the infected APK being opened (this method is Unstable)

6. Click the Green  *"Bind"*  Button

If you face problems while binding then consult the [TROUBLESHOOT](https://GitHub.com/Morsmalleo/AhMyth/blob/master/TROUBLESHOOT.md) file 
#
# 🎭 Payload URL Masker

#
# 👂 Listening
AhMyth is very unique in the sense that it contains a MultiPort Listener (Thanks to AhMyth, Morsmalleo & YagamiLight) which is capable of listening on and receiving multiple connections, from multiple Ports at the same time, all while keeping any of the connections received, alive with one another! 

Using the MultiPort Listener is very simple.

1. Type the Port number that was used when you built the payload APK
2. Wait for the infected APK to be launched/opened on the Victim Device.

Standalone payloads will connect straight away, both on Boot and on Launch! 

Bound payloads however, will only connect based on the Binding method you chose.
#
# Victims Lab
### 📷 Camera Manager
The Camera option in the *Victims Lab*, allows the user to snap photos using the Victim Devices camera without a Preview.

It's simple, to snap photos from the Victim Device, just do the following;

1. Click the Camera option in the Victims Lab

2. In the Top-middle of the Camera Tab, click the small drop menu to select the Camera you want to snap from, from here you can choose from two options;
- Front Camera 
- Back Camera

3. After selecting the Camera to be used, you can go ahead and click the *"Snap"*  Button.

4. Click the Red *"Save"* button at the top of the image holder, to save the the snapped photo. 

Do take note that the payload APK must be in use (AKA open and running) for the Camera to work properly, this is not a bug, it's due to One-time Permissions in Android version 9 and up, a way to bypass this will be found for future use!
#
### 📂 File Manager
The file browser is  very simple to use! 

1. Click the *File Browser*  tab next to the *Camera* Tab in the Victims Lab, 

2. Start browsing the Victim Device's storage 

3. If you find a file you want to save then double click it, and click the red *Save* button.

Take note this feature is still beta, as it only grants access to `storage/emulated/0/`, this will be updated, so be patient!
#
### 🎤 Microphone Manager
To record from the Victim Device Microphone, just do the following

1. Input the amount of seconds to record in the *"Duration*" box

2 Click the Red *"Record"*  button to start recording and be patient for the audio to return, the audio will return after the amount of time you inputted to record for, is up.

3. Click the Red *"Save"*  button to save the recording if you wish.

#
### 📍 Geolocation Manager
The Geolocation Manager will automatically display the current geographical whereabouts of the victim device while also displaying the Longitude and Latitude of the devices whereabouts in the black Log box.

#
### 📝 SMS Manager

#
### 📞 Contacts Manager