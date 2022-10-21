# Prerequisites

1. Java 11 Development Kit [openjdk-11-jdk]
```zsh
sudo apt install openjdk-11-jdk* -y
```
```bash
pacman install openjdk-11-jdk openjdk-11-jdk-headless -y
```

2. Git for Linux
```zsh
sudo apt install git* -y
```
```bash
pacman install git -y
```

#
# Debian Operating Systems
## Manual Installation

> 1. Git Clone the AhMyth source code.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```

> 2. Install the AhMyth dependencies
```zsh
sudo apt-get install aapt android-framework-res nodejs npm zipalign python3 python3-pip -y
```
```zsh
apt-get install aapt android-framework-res nodejs npm zipalign python3 python3-pip -y
```

> 3. Install electron globally
```zsh
sudo npm install -g electron@11.5.0
```
```zsh
npm install -g electron@11.5.0
```

> 4. Change Directories to the `AhMyth-Server` directory.
```zsh
cd AhMyth/AhMyth-Server
```

> 5. `pip install` the python3 requirements in order to use the *Payload URL Masker*
```zsh
pip3 install -r requirements.txt
```

> 6. Start AhMyth.
```zsh
npm start
```
```zsh
npx electron ./app --no-sandbox start
```

#
## Alternative - Auto Installation 

> 1. Git Clone the AhMyth source code.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```

> 2. Change Directories to the `AhMyth Server` directory.
```zsh
cd AhMyth/AhMyth-Server
```

> 3. Run the `autoinstall` file
```zsh
sudo ./autoinstall
```
```
./autoinstall
```

> 4. Install the python requirements
```zsh
pip3 install -r requirements.txt
```

> 5. Run AhMyth anywhere in the terminal
```zsh
ahmyth
```

### Arch Operating Systems
Coming soon!




