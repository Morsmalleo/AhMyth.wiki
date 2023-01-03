<p align="center">
<img src="https://github.com/Morsmalleo/AhMyth/blob/master/.github/IMG/macOS-logo.jpeg" alt="macOS logo" />
</p>

#
## <div align="center"><ins>Prerequisites</ins></div>
- BSD findUtils (Installed by default for every macOS Release)
> Required for the **Binding Feature**
>> Installed by default for every macOS release
#
- [Xcode CLI Tools](https://mac.install.guide/commandlinetools/index.html)
> Required for installing homebrew and other dependencies
from the bash Terminal
```bash
xcode-select --install
```
#
- [Homebrew](https://brew.sh/)
> Required for installing Dependencies
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" && brew update && brew analytics off
```
- [NodeJS & npm](https://formulae.brew.sh/formula/node#default)
> Required to run and use the Application
```bash
brew install node
```
- [Java Development Kit v11.0.16.1](https://formulae.brew.sh/formula/openjdk@11#default)
> Required for Decompiling, Building and Signing
```bash
brew install java11
```
- [Python3 & python3-pip](https://programwithus.com/learn/python/install-python3-mac)
> Required for the Payload URL Masker (currently not operational)
```bash
brew install python3
```
- [Git](https://git-scm.com/download/mac)
> Installed by default
```bash
brew install git
```
#

<br>
</br>

## <div align="center"><ins>Auto Installation</ins></div>
- Coming soon!

<br>
</br>

## <div align="center"><ins>Manual Installation</ins></div>

01. **Git clone the source code for AhMyth 
or download it as a `.zip` file**
```
git clone https://github.com/Morsmalleo/AhMyth
```
02. **Open a terminal or use your current terminal,
and install electron v11.5.0 globally using the `-g` flag**
```
npm install -g electron@11.5.0
```
03. **Change to the `AhMyth-Server` directory**
```
cd path/to/AhMyth/AhMyth-Server
```
04. **Install the python3 requirements**
```
pip3 install -r requirements.txt
```
05. **Start AhMyth**
```
npm start
```
## <div align="center"><ins>Information</ins></div>

This guide was written for macOS Big Sur, Monterey remains untested at the present time! If you experience any problems with AhMyth on macOS open an issue ticket about it immediately!
