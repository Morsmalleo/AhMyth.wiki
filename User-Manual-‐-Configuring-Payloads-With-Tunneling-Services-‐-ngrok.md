# <div align="center"><ins>Configuring Payloads With *'ngrok'*</div></ins>
### <div align="center"><ins>📶 LAN OPERATIONS (Your Own Network/Your Current Network)</div></ins>

<br>
</br>

01. Launch ngrok with the `tcp` flag followed by your own *Local IP address* and a *Local Port number* of your choice, refer to the example below for help.
```
ngrok tcp 10.0.2.15:4444
```

<br>
</br>

02. Once you've performed *Step 1*, you'll be greeted with a terminal output letting you know that *ngrok* has started tunneling, In the terminal output you were greeted with, you'll want to focus on the section that looks similar to the example below, This section contains what we will refer to from now on as our *Tunnel IP Address* and *Tunnel Port Number*.
```
0.tcp.ngrok.io:19876 => 10.0.2.15:4444
```  
- In this section, where it reads `0.tcp.ngrok.io`, this is the *Tunnel IP Address*, and where it reads `19876`, this is the *Tunnel Port Number*. 
- Please note that your own equivalents of these will differ but the steps will always remain the same regardless.

<br>
</br>

03. First, you will want to go ahead and copy the *Tunnel IP Address* (in the examples case, the *Tunnel IP Address* is `0.tcp.ngrok.io`) and paste it in the *Server IP* box in the *APK Builder* tab, then Secondly, you'll want to copy the *Tunnel Port Number* (in the examples case, the *Tunnel Port Number* is `19876`) and paste it into the *Server Port* box in the *APK Builder* tab also.

<br>
</br>

04. Go ahead and click the Red `⚡ | Build` button or the Green  `🔨 | Bind` button, and wait for the payload to be generated, once the payload has been generated you can install it onto the Victim Device.

<br>
</br>

05. After installing the generated payload onto the Victim Device, you can go ahead and start listening for the connection.

- Before we click the *Listen* button, it is EXTREMELY IMPORTANT that we input the original port number that we chose to start *ngrok* with in *Step 1* as the Port number to Listen on, *NOT THE TUNNEL PORT NUMBER WE USED IN *Step 3* AND BUILT THE PAYLOAD WITH IN *Step 4** (in the examples case, the original port number that was used when starting  *ngrok* in *Step 1* was `4444`).

<br>
</br>

### <div align="center"><ins>🌍 WAN OPERATIONS (Global)</div></ins>
01. Launch ngrok with the `tcp` flag followed by your IP address and port `443`, this is similar to *LAN Operations* with *ngrok*, with the only exception being that the original port number to start *ngrok* with will always be `443`, refer to the example below for help.
```
ngrok tcp 10.0.2.15:443
```

<br>
</br>

02. Once you've performed *Step 1*, you'll be greeted with a terminal output letting you know that *ngrok* has started tunneling, In the terminal output you were greeted with, you'll want to focus on the section that looks similar to the example below, This section contains what we will refer to from now on as our *Tunnel IP Address* and *Tunnel Port Number*.
```
0.tcp.ngrok.io:19876 => 10.0.2.15:443
```  
- In this section, where it reads `0.tcp.ngrok.io`, this is the *Tunnel IP Address*, and where it reads `19876`, this is the *Tunnel Port Number*. 
- Please note that your own equivalents of these will differ but the steps will always remain the same regardless.

<br>
</br>

03. First, you will want to go ahead and copy the *Tunnel IP Address* (in the examples case, the *Tunnel IP Address* is `0.tcp.ngrok.io`) and paste it in the *Server IP* box in the *APK Builder* tab, then Secondly, you'll want to copy the *Tunnel Port Number* (in the examples case, the *Tunnel Port Number* is `19876`) and paste it into the *Server Port* box in the *APK Builder* tab also.

<br>
</br>

04. Go ahead and click the Red `⚡ | Build` button or the Green  `🔨 | Bind` button, and wait for the payload to be generated, once the payload has been generated you can install it onto the Victim Device.

<br>
</br>

05. After installing the generated payload onto the Victim Device, you can go ahead and start listening for the connection.

- Before we click the *Listen* button, it is EXTREMELY IMPORTANT that we input the original port number that we chose to start *ngrok* with in *Step 1* as the Port number to Listen on, *NOT THE TUNNEL PORT NUMBER WE USED IN *Step 3* AND BUILT THE PAYLOAD WITH IN *Step 4** (in the examples case, the original port number that was used when starting  *ngrok* in *Step 1* was `443`).

<br>
</br>

# <div align="center"><ins>When Using 'ngrok' with AhMyth you Should Always...</div></ins>
Take note that your ngrok terminal outputs will be different to the examples above but the steps will all be the same nonetheless.

Take note that when using ngrok for WAN operations, the Victim's Android Device needs to have a strong internet connection.

Take note that when using AhMyth for LAN operations, the Server (Attacker) and Client (Victim) machines need to be on the same network.

Take note that WI-FI is required on both the Server (Attackers) Side, and the Client (Victims) side for both LAN and WAN operations to work, regardless if you have used ngrok.