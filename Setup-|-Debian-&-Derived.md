<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Morsmalleo/AhMyth/master/.github/IMG/AhMyth-Banner.png">
  <img alt="switches banner from light to dark" src="https://raw.githubusercontent.com/Morsmalleo/AhMyth/master/.github/IMG/AhMyth-Banner-dark.png">
</picture>

## Prerequisites
- [Java 11 Development Kik v11.0.16.1](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-debian-11)
```zsh
sudo apt-get install openjdk-11-jdk* -y
```
- [Git](https://www.fosslinux.com/64522/install-git-debian-linux.htm)
```zsh
sudo apt-get install git* -y
```
- [NodeJS & npm](https://www.vultr.com/docs/how-to-install-node-js--npm-on-debian-11/)
```zsh
sudo apt-get install nodejs npm -y
```
- [Python3 & pip3](https://docs.python-guide.org/starting/install3/linux/)
```zsh
sudo apt-get install python3 python3-pip -y
```
## Auto Installation 
1. Git Clone the AhMyth source code.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```
2. Change Directories to the `AhMyth Server` directory.
```zsh
cd path/to/AhMyth/AhMyth-Server
```
3. Run the `autoinstall` file
```zsh
sudo ./autoinstall
```
4. Install the python requirements
```zsh
pip3 install -r requirements.txt
```
5. Run AhMyth anywhere in the terminal
```zsh
ahmyth
```

## Manual Installation
1. Git Clone the AhMyth source code.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```
2. Install `electron v11.5.0` globally using `npm`.
```zsh
sudo npm install -g electron@11.5.0
```

3. Change Directories to the `AhMyth-Server` directory.
```zsh
cd path/to/AhMyth/AhMyth-Server
```

4. `pip install` the python3 requirements in order to use the *Payload URL Masker* - (Skip This step if you don't want to use it)
```zsh
pip3 install -r requirements.txt
```

5. Start AhMyth.
```zsh
npm start
```
```zsh
npx electron ./app --no-sandbox start
```
# Information
This Setup Guide is for Debian 9 through Debian 11 as well as any Debian Derived Linux Distro that uses *APT (Advanced Package Tool)*