# SETUP GUIDE
## Setup for Linux Machines
#
### From Source
### • Root
    $ git clone https://github.com/Morsmalleo/AhMyth
    $ npm install -g electron@9.4.4
    $ apt-get install python3* python3-pip* aapt* android-framework-res* zipalign* -y
    $ cd AhMyth/AhMyth-Server
    $ pip3 install -r requirements.txt
    $ npx electron ./app --no-sandbox start

### • User
    $ git clone https://github.com/Morsmalleo/AhMyth
    $ sudo npm install -g electron@9.4.4
    $ sudo apt-get install python3* python3-pip* aapt* android-framework-res* zipalign* -y
    $ cd AhMyth/AhMyth-Server
    $ pip3 install -r requirements.txt
    $ npm start
#
### From Source {Automatic} (kali/Parrot)
### • Root
    $ git clone https://github.com/Morsmalleo/AhMyth
    $ cd AhMyth/AhMyth-Server/
    $ ./autoinstall
    $ npx electron ./app --no-sandbox start

Alternatively edit the `ahmyth` script at `/use/local/sbin/`
and replace `npm start` with `npx electron ./app --no-sandbox start`
the type `ahmyth` anywhere in the terminal to launch AhMyth at will as root.

### • User
    $ git clone https://github.com/Morsmalleo/AhMyth
    $ cd AhMyth/AhMyth-Server/
    $ sudo ./autoinstall
    $ ahmyth (shortcut command to launch AhMyth anywhere in the terminal)
#
### From Binary
### • Root
1. Wait patiently, binaries for `Root` will be back soon!

### • User
1. Wait patiently, binaries for `User` will be back soon!
# 
## Setup for Windows Machines
#
• Windows Setup Instructions Coming Soon
#