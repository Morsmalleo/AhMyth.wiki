# SETUP GUIDE | LINUX
## Prerequisites
- Java 11 Development Kit
- npm & NodeJS
- electron 9.4.4
- zipalign
- Git for Linux
- aapt
- android-framework-res
#
### From Source | Manual
### • Root

    
    1. git clone https://github.com/Morsmalleo/AhMyth
    2. npm install -g electron@9.4.4    
    3. apt-get install python3* python3-pip* aapt* android-framework-res* zipalign* -y    
    4. cd AhMyth/AhMyth-Server
    5. pip3 install -r requirements.txt
    6. npx electron ./app --no-sandbox start

### • User
    1. git clone https://github.com/Morsmalleo/AhMyth
    2. sudo npm install -g electron@9.4.4
    3. sudo apt-get install python3* python3-pip* aapt* android-framework-res* zipalign* -y
    4. cd AhMyth/AhMyth-Server
    5. pip3 install -r requirements.txt
    6. npm start
#
### From Source | Automatic (Kali/Parrot)
### • Root
    1. git clone https://github.com/Morsmalleo/AhMyth
    2. cd AhMyth/AhMyth-Server/
    3. ./autoinstall
    4. ahmyth (shortcut command to launch AhMyth anywhere in the terminal)

### • User
    1. git clone https://github.com/Morsmalleo/AhMyth
    2. cd AhMyth/AhMyth-Server/
    3. sudo ./autoinstall
    4. ahmyth (shortcut command to launch AhMyth anywhere in the terminal)
#
### From Binary
### • Root
1. Wait patiently, binaries for `Root` will be back soon!

### • User
1. Wait patiently, binaries for `User` will be back soon!