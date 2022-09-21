Prerequisites
=============
- Java 11 Development Kit

- npm & NodeJS

- Git for Linux

- zipalign

Setup
=====
Debian Operating Systems
========================

1. Git Clone the AhMyth source code.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```

2. Install the AhMyth dependencies
```zsh
sudo apt-get install aapt android-framework-res openjdk-11-jdk* nodejs npm zipalign python3 python3-pip -y
```
```zsh
apt-get install aapt android-framework-res openjdk-11-jdk* nodejs npm zipalign python3 python3-pip -y
```

3. Install electron globally
```zsh
sudo npm install -g electron@11.5.0
```
```zsh
npm install -g electron@11.5.0
```

4. Change Directories to the `AhMyth-Server` directory.
```zsh
cd AhMyth/AhMyth-Server
```

5. `pip install` the python3 requirements in order to use the *Payload URL Masker*
```zsh
pip3 install -r requirements.txt
```

6. Start AhMyth.
```zsh
npm start
```
```zsh
npx electron ./app --no-sandbox start
```


Alternative: Automatic AhMyth Installation 
-------------------------------------------

1. Git Clone the AhMyth source code.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```

02. Change Directories to the `AhMyth Server` directory.
```zsh
cd AhMyth/AhMyth-Server
```

03. Run the `autoinstall` file
```zsh
sudo ./autoinstall
```
```
./autoinstall
```

04. Run AhMyth anywhere in the terminal
```zsh
ahmyth
```

Arch Operating Systems
======================
Coming soon!




