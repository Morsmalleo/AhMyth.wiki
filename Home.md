
<table align="center">
  <!-- Banner spans both columns -->
  <tr>
    <td colspan="2">
      <picture>
        <source
          media="(prefers-color-scheme: dark)"
          srcset="https://raw.githubusercontent.com/Morsmalleo/AhMyth/master/.github/IMG/AhMyth-light-banner.png"
          style="width:100%">
        <img
          alt="switches banner from light to dark"
          src="https://raw.githubusercontent.com/Morsmalleo/AhMyth/master/.github/IMG/AhMyth-dark-banner.png"
          style="width:100%"
      </picture>
    </td>
  </tr>

  <!-- Creator -->
  <tr>
    <td><strong>Creator:</strong></td>
    <td><a href="https://GitHub.com/AhMyth">Ahmed Al "AhMyth" Hadjri</a></td>
  </tr>
 
  <!-- Maintainer -->
  <tr>
    <td><strong>Maintainer:</strong></td>
    <td><a href="https://GitHub.com/Morsmalleo">Morsmalleo</a></td>
  </tr>

  <!-- First Release -->
  <tr>
    <td><strong>First Release:</strong></td>
    <td>1.0-beta.1</td>
  </tr>

  <!-- Latest Release -->
  <tr>
    <td><strong>Latest Release:</strong></td>
    <td>1.0-beta.5a</td>
  </tr>

  <!-- Server OS -->
  <tr>
    <td><strong>Server OS:</strong></td>
    <td>
      <ul>
        <li>Windows 10 (64bit)</li>
        <li>Linux (see "Supported Platforms" section for more info)</li>
        <li>macOS (see "Supported Platforms" section for more info)</li>
      </ul>
    </td>
  </tr>

  <!-- Client/Payload OS -->
  <tr>
    <td><strong>Client/Payload OS:</strong></td>
    <td>
      <ul>
        <li>Android</li>
        <li>Windows (Coming Soon)</li>
      </ul>
    </td>
  </tr>

  <!-- Languages -->
  <tr>
    <td><strong>Language(s):</strong></td>
    <td>
      <ul>
        <li>Server: JavaScript, HTML, CSS</li>
        <li>Client/Payload: Java</li>
      </ul>
    </td>
  </tr>

  <!-- Frameworks -->
  <tr>
    <td><strong>Framework(s):</strong></td>
    <td>
      <ul>
        <li>Server: Electron (built on Node.js + Chromium)</li>
        <li>Web UI: AngularJS</li>
      </ul>
    </td>
  </tr>

  <!-- Libraries / Runtimes -->
  <tr>
    <td><strong>Library / Runtime:</strong></td>
    <td>
      <ul>
        <li>Node.js (JavaScript runtime used by Electron)</li>
        <li>AngularJS (front-end framework/library)</li>
        <li>Socket.io (real-time bidirectional communication)</li>
      </ul>
    </td>
  </tr>
</table>


AhMyth was once a powerful open-source [Remote Administration Tool](https://www.checkpoint.com/cyber-hub/threat-prevention/what-is-remote-access-trojan/#:~:text=Remote%20access%20trojans%20(RATs)%20are,Report%20Demo%20Endpoint%20RAT%20Protection) that can be used to access informational data from an Android device. Through it, an attacker can access critical information such as the current geographical location of the device being attacked. In advanced use cases, it can be used to hack the remote client’s microphone, launch recordings, get camera snapshots, and also read personal messages on the attacked device.

As a remote administration tool, AhMyth has two parts which enable it to effectively perform its functions. It has a server-side which acts like a desktop application that is built with [electron framework](https://GitHub.com/electron/electron) which is based on [Node.js](https://nodejs.org/en/) & [Chromium](https://www.chromium.org/chromium-projects/) and is used by the [Atom editor](https://github.com/atom/atom) and many other [apps](https://www.electronjs.org/apps). The server side is used by the attacker as the control panel through which connections are made to the AhMyth software that is installed on the remote client’s Android device. The client-side of AhMyth, which is written in [smali](https://github.com/JesusFreke/smali), works as the Android application and can be used as a backdoor.

<br></br>

# <div align="center">Ease of Use</div>

AhMyth was designed with a [GUI](https://en.m.wikipedia.org/wiki/Graphical_user_interface) interface which makes use of [HTML](https://en.m.wikipedia.org/wiki/HTML) & [CSS](https://en.m.wikipedia.org/wiki/CSS) to render its Tabs, as well as [JavaScript](https://en.m.wikipedia.org/wiki/JavaScript) to allow the user to control the GUI and its functions, making AhMyth one of the easiest RATs to use. 

<br></br>

# <div align="center">How it Works?</div>

For this tool to be used to carry out an attack, the payload built by the Server, must be installed and launched on the targeted Android device. The attacker will be able to have a view of the remote client's device from the tool's target menu. After this, the attacker simply selects a favorable port from which an attack can be launched and begins to listen on the targeted Android device.

When deployed on a target device this tool can be used to access personal information such as text messages and call logs. The attacker can also gain access to the remote client's browser cookies and know the web pages that have been visited using the device. Apart from allowing an attacker to view the remote client's personal messages, AhMyth can also enable messages to be sent from the remote client's Android device to another phone without the consent of the of the owner of the remote device.

<br></br>

# <div align="center">Features</div>

<table align="center">
  <tr>
    <td><strong>APK Payload Binder</strong></td>
    <td>Capable of backdooring original APK files (with some exceptions) using methods similar to Metasploit’s <code>msfvenom -x</code> template for APKs.</td>
  </tr>
  <tr>
    <td><strong>File Manager</strong></td>
    <td>View and browse the target device’s file system, including firmware.</td>
  </tr>
  <tr>
    <td><strong>Remote Mic &amp; Camera Access</strong></td>
    <td>Snap pictures without preview and record audio remotely from the remote client’s device.</td>
  </tr>
  <tr>
    <td><strong>Call Logs Access</strong></td>
    <td>Retrieve and view the remote client’s call history.</td>
  </tr>
  <tr>
    <td><strong>SMS Access</strong></td>
    <td>Read and send SMS messages from the target device.</td>
  </tr>
  <tr>
    <td><strong>Device GPS Location</strong></td>
    <td>Track the remote client’s geographical location in real time.</td>
  </tr>
</table>

<br></br>

# <div align="center">Supported Platforms</div>

<table align="center">
  <thead>
    <tr>
      <th><strong>Supported Operating System & Distributions</strong></th>
      <th><strong>Version / Distribution</strong></th>
    </tr>
  </thead>
  <tbody>
    <!-- Windows -->
    <tr>
      <td rowspan="2"><strong>Windows</strong></td>
      <td>10</td>
    </tr>
    <tr>
      <td>11</td>
    </tr>
    <!-- Linux -->
    <tr>
      <td rowspan="8"><strong>Linux</strong></td>
      <td>Debian</td>
    </tr>
    <tr><td>Ubuntu</td></tr>
    <tr><td>Mint</td></tr>
    <tr><td>Kali</td></tr>
    <tr><td>Parrot OS</td></tr>
    <tr><td>Arch Linux</td></tr>
    <tr><td>BlackArch Linux</td></tr>
    <tr><td>Manjaro Linux</td></tr>
    <!-- macOS -->
    <tr>
      <td rowspan="3"><strong>macOS</strong></td>
      <td>Catalina</td>
    </tr>
    <tr><td>Big Sur</td></tr>
    <tr><td>Monterey</td></tr>
  </tbody>
</table>
