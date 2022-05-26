Prerequisites
=============
- [x] Java 11 Development Kit (openjdk)
    
- [X] npm & NodeJS

- [X] Git for Linux

- [X] zipalign

Source Setup
============
Source Setup - Root
-------------------
**Step 1: Clone the AhMyth repository**
    
    git clone https://github.com/Morsmalleo/AhMyth

**Step 2: Install *npm* & *NodeJS***
    
    apt-get install npm* nodejs* -y

**Step 3: Install electron v10.3.0 Globally**

    npm install -g electron@10.3.0

**Step 4: Install *aapt* & *zipalign* for Decompiling, Building & Signing.**
   
    apt-get install aapt* zipalign* -y

**Step 6: Install python3 & python3-pip**

    apt-get install python3 python3-pip

**Step 6: CD into the *"AhMyth-Server"* directory and install the python requirements**

    cd AhMyth/AhMyth-Server && pip3 install -r requirements.txt

**Step 7: Now we can start AhMyth as ROOT**
    
    npx electron ./app --no-sandbox start


Source Setup - User
-------------------
**Step 1: Clone the AhMyth repository**
    
    git clone https://github.com/Morsmalleo/AhMyth

**Step 2: Install *npm* & *NodeJS***
    
    sudo apt-get install npm* nodejs* -y

**Step 3: Install electron v10.3.0 Globally**

    sudo npm install -g electron@10.3.0

**Step 4: Install *aapt* & *zipalign* for Decompiling, Building & Signing.**
   
    sudo apt-get install aapt* zipalign* -y

**Step 6: Install python3 & python3-pip**

    sudo apt-get install python3 python3-pip

**Step 6: CD into the *"AhMyth-Server"* directory and install the python requirements**

    cd AhMyth/AhMyth-Server && pip3 install -r requirements.txt

**Step 7: Now we can start AhMyth as regular USER**
    
    npm start


Source Setup | Debian Automatic 
===============================
Automatic Setup - Root
----------------------
**Step 1: First clone AhMyth to your Home Directory**

    git clone https://github.com/Morsmalleo/AhMyth

**Step 2: Now CD into the AhMyth-Server directory**
    
    cd AhMyth/AhMyth-Server/

**Step 3: Now run the *"Autoinstall"* script**

    ./autoinstall

**Step 4: Now run the newly created AhMyth system shortcut command*"

    ahmyth

Automatic Setup - User
----------------------
**Step 1: First clone AhMyth to your Home Directory**

    git clone https://github.com/Morsmalleo/AhMyth

**Step 2: Now CD into the AhMyth-Server directory**
    
    cd AhMyth/AhMyth-Server/

**Step 3: Now run the *"Autoinstall"* script**

    sudo ./autoinstall

**Step 4: Now run the newly created AhMyth system shortcut command**

    ahmyth