![Debian-logo ](https://github.com/Morsmalleo/AhMyth/blob/master/.github/IMG/Debian-logo.jpeg)
#
## <div align="center"><ins>Prerequisites</ins></div>
- [Java Development Kit v11.0.16.1](https://www.oracle.com/au/java/technologies/javase/jdk11-archive-downloads.html)
> Required for Decompiling, Building and Signing.
```zsh
sudo apt-get install openjdk-11-jdk -y
```
#
- [Python3 & pip3](https://docs.python-guide.org/starting/install3/linux/)
> Required for the Payload URL Masker (currently not operational)
```zsh
sudo apt-get install python3 python3-pip -y
```
#
- [NodeJS & npm](https://www.vultr.com/docs/how-to-install-node-js--npm-on-debian-11/)
> Required to run & use the application
```zsh
sudo apt-get install nodejs npm -y
```
#
- [GNU findUtils](https://ftp.gnu.org/gnu/findutils/?C=M;O=D)
> Required for the **Binding Feature**
>> Should be installed by default for all Linux Distro's
```zsh
sudo apt-get install findutils* -y
```
#
- [Zipalign](https://developer.android.com/studio/command-line/zipalign)
> 64bit Debian & Derivative Distro's don't require this, this is only required for signing on 32bit Debian & Derivative Distro's .
```zsh
sudo apt-get install zipalign -y
```
#
- [Git](https://www.fosslinux.com/64522/install-git-debian-linux.htm)
> Optional
```zsh
sudo apt-get install git -y
```
#

<br>
</br>

## <div align="center"><ins>Auto Installation</ins></div>

1. Download the AhMyth source code as a `.zip` file,
or use Git Clone.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```
2. Open a terminal or use your current terminal,
and Change Directories to the `AhMyth Server` directory.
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

<br>
</br>

## <div align="center"><ins>Manual Installation</ins></div>

1. Download the AhMyth source code as a `.zip` file,
or use Git Clone.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```
2. Open a terminal or use your current terminal,
and install `electron v11.0.0` globally using `npm`.
```zsh
sudo npm install -g electron@11.0.0
```
3. Change Directories to the `AhMyth-Server` directory.
```zsh
cd path/to/AhMyth/AhMyth-Server
```
4. `pip install` the python3 requirements in order to 
use the *Payload URL Masker* - (Skip This step as it's currently not operational)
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
#

<br>
</br>

## <div align="center"><ins>Information</ins></div>

This Setup Guide is for Debian OS as well as any Debian Derived Linux Distro that uses *APT (Advanced Package Tool)*