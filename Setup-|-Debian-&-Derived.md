# Disclaimer
This Setup Guide is for Debian Linux + the following Debian Derived Linux distro's
- Kali Linux
- ParrotOS
- Ubuntu
- DONT SEE YOUR OS HERE? OPEN AN ISSUE.

# Prerequisites
> 1. Java 11 Development Kik 11.0.16.1
```zsh
sudo apt-get install openjdk-11-jdk* -y
```
> 2. Git for Linux
```zsh
sudo apt-get install git* -y
```

> 3. NodeJS & npm
```zsh
sudo apt-get install nodejs npm -y
```
> 4. Python3 & pip3
```zsh
sudo apt-get install python3 python3-pip -y
```
## Auto Installation 
> 1. Git Clone the AhMyth source code.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```
> 2. Change Directories to the `AhMyth Server` directory.
```zsh
cd path/to/AhMyth/AhMyth-Server
```
> 3. Run the `autoinstall` file
```zsh
sudo ./autoinstall
```
> 4. Install the python requirements
```zsh
pip3 install -r requirements.txt
```
> 5. Run AhMyth anywhere in the terminal
```zsh
ahmyth
```

## Manual Installation
> 1. Git Clone the AhMyth source code.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```
> 2. Install `electron v11.5.0` globally using `npm`.
```zsh
sudo npm install -g electron@11.5.0
```

> 3. Change Directories to the `AhMyth-Server` directory.
```zsh
cd path/to/AhMyth/AhMyth-Server
```

> 4. `pip install` the python3 requirements in order to use the *Payload URL Masker* - (Skip This step if you don't want to use it)
```zsh
pip3 install -r requirements.txt
```

> 5. Start AhMyth.
```zsh
npm start
```
```zsh
npx electron ./app --no-sandbox start
```