# <div align="center">Table of contents</div>

<!--ts-->
   * [APK Builder](#apk-builder)
      * [🐞 Standalone Payload](https://github.com/Morsmalleo/AhMyth/wiki/Page-7.-User-Manual#-standalone-payload)
      * [🪲 Template an Original APK](https://github.com/Morsmalleo/AhMyth/wiki/Page-7.-User-Manual/#-template-an-original-apk)
   * [📶 Configuring Payloads With Tunneling Services](#-configuring-payloads-with-tunneling-services)
   * [👂 Listening](#-listening)
   * [🔬 Laboratory](#-laboratory)
      * [📷 Camera Manager](https://github.com/Morsmalleo/AhMyth/wiki/Page-7.-User-Manual#-camera-manager)
      * [📂 File Manager](https://github.com/Morsmalleo/AhMyth/wiki/Page-7.-User-Manual#-file-manager)
      * [🎙️ Microphone Manager](https://github.com/Morsmalleo/AhMyth/wiki/Page-7.-User-Manual#%EF%B8%8F-microphone-manager)
      * [📍 Geolocation Manager](https://github.com/Morsmalleo/AhMyth/wiki/Page-7.-User-Manual#-geolocation-manager)
      * [📝 SMS Manager](https://github.com/Morsmalleo/AhMyth/wiki/Page-7.-User-Manual#-sms-manager)
      * [👥 Contacts Manager](https://github.com/Morsmalleo/AhMyth/wiki/Page-7.-User-Manual#-contacts-manager)
      * [❔ Coming Soon](#coming-soon)
      * [❔ Coming Soon](#coming-soon)
   * [Manually Template Original APK Files](#coming-soon)
      
<!--te-->

<br>
</br>

# <div align="center">APK Builder</div>
## <div align="center"><ins>🐞 Standalone Payload</ins></div>

To build a standalone AhMyth payload, all you need to do is the following;

1. Launch AhMyth

2. Click the `APK Builder` Tab

3. Type your IP address into the *Server IP* box

4. Type your Port number into the *Server Port*  Box. You can choose any port number between *1024 & 65535*

5. Click the Red `⚡|Build` Button

If you face problems while building then consult the AhMyth [Troubleshoot Wiki](https://github.com/Morsmalleo/AhMyth/wiki/Page-8.-Troubleshoot)

<br>
</br>

## <div align="center"><ins>🪲 Template an Original APK</ins></div>

To use a legit APK as a Template for your next AhMyth payload, all you need to do is the following;

1. In the *APK Builder*  Tab, click the **Bind with another APK**  Check box

2. Click the black *Browse APK* button and browse for the original APK you want to use a template for your next AhMyth Payload

3. Type your IP address into the *Server IP* box

4. Type your Port number into the **Server Port** Box. You can choose any port number between *1024* & *65535*

5. Select a Binding Method. 

- On Boot Method - This method requires the remote device to restart in order for the client to establish a connection to the server upon the infected APK being launched.

- On Activity Method - This method establishes connection from the client to the server upon the infected APK being launched at any time after installation, No restart is required for the remote device using this method.

6. Click the Green `🔨|Bind` Button.

If you face problems while binding then consult the AhMyth [Troubleshoot Wiki.](https://github.com/Morsmalleo/AhMyth/wiki/Page-8.-Troubleshoot)

<br>
</br>

# <div align="center">📶 Configuring Payloads With Tunneling Services</div>

- [With 'ngrok'](https://github.com/Morsmalleo/AhMyth/wiki/User-Manual-%E2%80%90-Configuring-Payloads-With-Tunneling-Services-%E2%80%90-ngrok)
- [With 'Portmap.io'(Being Written)]()
- [With 'playit.gg'](https://github.com/Morsmalleo/AhMyth/wiki/User-Manual-%E2%80%90-Configuring-Payloads-With-Tunneling-Services-%E2%80%90-playit.gg)

<br>
</br>

# <div align="center">👂 Listening</div>

AhMyth is very unique in the sense that it contains a MultiPort Listener which is capable of listening on and receiving multiple connections, from multiple Ports at the same time, all while keeping any of the connections received, alive with one another! 

Using the MultiPort Listener is very simple.

1. Type the Port number that was used when you built the payload APK and Click `>_ Listen`.
2. Wait for the infected APK to be launched/opened on the Remote Device.
3. Once you are done with the all of the remote client's, you can go ahead and click the `>_ Stop` button to disconnect 
the Server from all active clients/payloads on any specific port, make sure you type the port you want to drop client connections from beforehand.

Standalone payloads will connect straight away, both on Boot and on Launch! 
Bound payloads however, will only connect based on the Binding method you chose.

<br>
</br>

# <div align="center">🔬 LABORATORY</div>
## <div align="center"><ins>📷 Camera Manager</ins></div>

The Camera option in the *Laboratory*, allows the user to snap photos using the Remote Devices camera without a Preview.

It's simple, to snap photos from the Remote Device, just do the following;

1. Click the `Camera Tab` in the Laboratory

2. In the Top-middle of the `Camera Tab`, click the small drop menu to select the Camera you want to snap from.

- From here, you can choose two options;

  - Front Camera 
  - Back Camera

3. After selecting the Camera to be used, you can go ahead and click the *Snap* Button.

4. Click the Red *Save* button at the top of the image holder, to save the the snapped photo. 

Do take note that the payload APK must be in use (AKA open and running) for the Camera to work properly, this is not a bug, it's due to One-time Permissions in Android version 9 and up, a way to bypass this will be found for future use!

<br>
</br>

## <div align="center"><ins>📂 File Manager</ins></div>

1. Click the `File Browser` tab next to the `Camera` Tab in the Laboratory, 

2. Start browsing the Remote Device's storage 

3. If you find a file you want to save then double click it, and click the red *Save* button.

Take note this feature is still beta, as it only grants access to `storage/emulated/0/`, this will be updated, so be patient!

<br>
</br>

## <div align="center"><ins>🎙️ Microphone Manager</ins></div>

To record from the Remote Device Microphone, just do the following

1. Input the amount of seconds to record in the *Duration* box

2 Click the Red *Record*  button to start recording and be patient for the audio to return, the audio will return after the amount of time you inputted to record for, is up.

3. Click the Red *Save* button to save the recording if you wish.

<br>
</br>

## <div align="center"><ins>📍 Geolocation Manager</ins></div>

The Geolocation Manager will automatically display the current geographical whereabouts of the remote device while also displaying the Longitude and Latitude of the devices whereabouts in the black Log box.

Take note that the Labs location feature only works when the remote Device's GPS is turned on.

If the Geolocation Manager fails to find the devices whereabouts, and you know for sure that devices GPS is active, then click the Black *Refresh Button*, if it still fails then open an Issue Ticket.

<br>
</br>

## <div align="center"><ins>📝 SMS Manager</ins></div>

The SMS manager has 2 features;
- Sending Messages
- Reading Messages

#### Sending Messages:
1. In the *"Send SMS"* Tab, type out the message to be sent into the Large Blank Message Box 

2. Input the Phone Number the message will be sent to, then click the *"Send"* button

#### Reading Messages:
1. Click the *"SMS List"* Tab within the SMS tab in the Laboratory

2. Click any of the messages you see to read them

3. Click the Red *"Save"* button to save the message being viewed if you wish.

<br>
</br>

## <div align="center"><ins>👥 Contacts Manager</ins></div>

The Contacts Manager is very simple, to use the contacts manager just do the following; 

1. Click the *Contacts* Tab in the Laboratory

2. Click the Red *Save* Button to save any number you see.

<br>
</br>

## <div align="center"><ins>Coming Soon</ins></div>

<br>
</br>

## <div align="center"><ins>Coming Soon</ins></div>

<br>
</br>

# <div align="center">Manually Template Original APK Files</div>
## <div align="center"><ins>Coming Soon</ins></div>

