# <div align="center"><ins>Configuring Payloads With *'ngrok'*</div></ins>
### <div align="center"><ins>📶 LAN OPERATIONS (Your Own Network/Your Current Network)</div></ins>

<br>
</br>

01. Launch ngrok with the tcp flag followed by your IP address and a port number of your choice, refer to the example below for help.
```
ngrok tcp 10.0.2.15:4444
```
02. Once you've done step 1, you'll be greeted with a terminal output, you'll want to focus on the section that looks something like the example below.
```
0.tcp.ngrok.io:19876 => 10.0.2.15:4444
```
03. In the example in *Step 2* where it reads `0.tcp.ngrok.io:19876`, this is what your AhMyth Server IP address and Port number will be when we build an AhMyth payload, You'll want to copy `0.tcp.ngrok.io` and paste it in the Server IP box in the APK Builder and then copy where it reads `19876` and paste it in AhMyth Port box.
04. Go ahead and click the Red `⚡ | Build` or Green  `🔨 | Bind` button

<br>
</br>

### <div align="center"><ins>🌍 WAN OPERATIONS (Global)</div></ins>
01. Launch ngrok with the `tcp` flag followed by your IP address and Port `443`, refer to the example below for help.
```
ngrok tcp 10.0.2.15:443
```
02. Once you've done step 1, you'll be greeted with a terminal output, you'll want to focus on the section that looks something like the example below.
```
0.tcp.ngrok.io:19876 => 10.0.2.15:443
```
03. In the example in *Step 2* where it reads `0.tcp.ngrok.io:19876`, this is what your AhMyth Server IP address and Port number will be when we build an AhMyth payload, You'll want to copy `0.tcp.ngrok.io` and paste it in the Server IP box in the APK Builder and then copy where it reads `19876` and paste it in AhMyth Port box.

04. Go ahead and click the Red `⚡ | Build` or Green  `🔨 | Bind` button

<br>
</br>

# <div align="center"><ins>When using ngrok with AhMyth you should...</div></ins>
Take note that your ngrok terminal outputs will be different to the examples above but the steps will all be the same nonetheless.

Take note that when using ngrok for WAN operations, the Victim's Android Device needs to have a strong internet connection.

Take note that when using AhMyth for LAN operations, the Server (Attacker) and Client (Victim) machines need to be on the same network.

Take note that WI-FI is required on both the Server (Attackers) Side, and the Client (Victims) side for both LAN and WAN operations to work, regardless if you have used ngrok.