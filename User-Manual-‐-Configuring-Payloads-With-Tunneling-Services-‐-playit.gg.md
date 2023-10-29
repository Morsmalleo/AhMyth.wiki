# <div align="center"><ins>Configuring Payloads With 'playit.gg'</div></ins>
### <div align="center"><ins>📶 LAN OPERATIONS (Your Own Network/Your Current Network)</div></ins>

01. Download the `playit.gg` executable file, then launch the executable file and minimise it to the background, then log into your `playit.gg` account.
02. Create a `TCP (Protocol)` using a "Shared IP".
03. Leave "Port Count" as 1.
04. Set your *"Local Port"* to your own preferred Local Port Number (something like `4444` or the default AhMyth port `42474` will do).
05. Tick *"enable tunnel"* and then click *"add tunnel"*.
06. Once the tunnel has been created, scroll to the bottom of the page and change the *"Local Address"* from `127.0.0.1` to your own local IP Address.
07. Copy the *Tunnels public IP* and *Tunnel PORT Number*.
08. Paste the *Tunnel IP* into the AhMyth *Server IP* box in the APK Builder Tab.
09. Paste the *Tunnel PORT Number* into the AhMyth *Server Port* box in the APK Builder Tab.
10. Click the *Build/Bind* button and wait for the *Building* and *Signing* process to finish.
11. Install the generated payload on to the victim android device
12. THIS STEP IS IMPORTANT - Input the *Local Port number* you chose before you created the tunnel into the *Port* box in the main "Victims" Tab in AhMyth and click the Listen button.

<br>
</br>

### <div align="center"><ins>🌍 WAN OPERATIONS (Global)</div></ins>

01. Download the `playit.gg` executable file, then launch the executable file and minimise it to the background, then log into your `playit.gg` account.
02. Create a `TCP (Protocol)` using a "Shared IP".
03. Leave "Port Count" as 1.
04. Set your *"Local Port"* to either port number `80` or port `8080`.
05. Tick *"enable tunnel"* and then click *"add tunnel"*.
06. Once the tunnel has been created, scroll to the bottom of the page and change the *"Local Address"* from `127.0.0.1` to your own local IP Address.
07. Copy the *Tunnel Public IP* and *Tunnel PORT Number*.
08. Paste the *Tunnel IP* into the AhMyth *Server IP* box in the APK Builder Tab.
09. Paste the *Tunnel PORT Number* into the AhMyth *Server Port* box in the APK Builder Tab.
10. Click the *Build/Bind* button and wait for the *Building* and *Signing* process to finish.
11. Install the generated payload on to the victim android device
12. THIS STEP IS IMPORTANT - Input port number `80` or `8080` (depending on which one you you chose to use) into the *Port* box in the main "Victims" Tab in AhMyth and click the Listen button.