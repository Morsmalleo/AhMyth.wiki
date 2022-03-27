# APK Builder
### 🐞 Standalone Payload
This process is very easy, to build a standalone AhMyth payload all you need to do is the following;

- Click the *"APK Builder Tab"*
- Type your IP address into the *Server IP* box 
- Type your Port number into the *Server Port*  Box, choose any port number between *1024*  &  *65535*
- Click the Red *"Build"*  Button
#
### 🪲 Bind Payload
This process is also quite easy, it may not work on every APK you try it with, but it will work with most.

1. in the *"APK Builder"*  Tab, click the *"Bind with another APK"*  Check box
2. Click the black *"Browse APK"*  button and browse for the original APK you want to bind with
3. Type your IP address into the *Server IP*  box
4. Type your Port number into the *Server Port*  Box
5. Choose a Binding Method, you can choose from two binding methods
- On Boot - Requires Victim Device to restart in order to establish a connection
- On Launch - Establishes connection upon the infected APK being opened
6. Click the Green  *"Bind"*  Button
#
# 🎭 Payload URL Masker

#
# 👂 Listening
AhMyth is very unique in the sense that it contains a MultiPort Listener capable of listening on multiple ports for connections at the same time, using the MultiPort Listener is very simple.

- Type the port number that was used when you built the payload APK
-  

#
# Victims Lab
### 📷 Camera
The Camera option in the *Victims Lab*, allows the user to snap photos using the Victim Devices camera without a Preview.

It's simple, click the little drop down menu to select either the Front or Back Camera options for snapping photos, then click the *Snap* button!

If you want to save the photo afterwards, just click the red *Save* button, and the downloads will be located in the `AhMyth/Downloads` directory.

Do take note that the payload APK must be in use (open and running) for the Camera to work properly, this is not  a bug, it's due to One-time Permissions in Android version 9 and up.
#
### 📂 Files Browser
The file browser is also very simple to use, just click the *File Browser*  tab next to the *Camera* Tab in the Victims Lab, and start browsing, if you find a file you want to save then double click it, and click the red *Save* button.

Take note this feature is still beta, as it only grants access to `storage/emulated/0/`, this will be updated, so be patient!
#
### 🎤 Microphone

#
### 📍 Geolocation

#
### 📝 SMS Read & Dump

#
### 📞 Call Logs