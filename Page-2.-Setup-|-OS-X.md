<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Morsmalleo/AhMyth/master/.github/IMG/AhMyth-Banner.png">
  <img alt="switches banner from light to dark" src="https://raw.githubusercontent.com/Morsmalleo/AhMyth/master/.github/IMG/AhMyth-Banner-dark.png">
</picture>

# Prerequisites
- [Xcode Command Line Tools](https://mac.install.guide/commandlinetools/4.html)
```bash
xcode-select --install
```
- [Homebrew](https://brew.sh/)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" && brew update && brew analytics off
```
- [Git](https://formulae.brew.sh/formula/git#default)
```
brew install git
```
- [NodeJS & npm](https://formulae.brew.sh/formula/node#default)
```bash
brew install node
```
- [Java 11 Development Kit](https://formulae.brew.sh/formula/openjdk@11#default)
```bash
brew install java11
```
- [Python3 & python3-pip](https://programwithus.com/learn/python/install-python3-mac)
```bash
brew install python3
```

## Auto Installation

Coming soon!

## Manual Installation
01. **Git clone the source code for AhMyth**
```
git clone https://github.com/Morsmalleo/AhMyth
```
02. **Install electron v11.5.0 globally using the `-g` flag**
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
## Information
This guide was written for macOS Catalina Up to Big Sur, Monterey remains untested at the present time! If you experience any problems with AhMyth on macOS open an issue ticket about it immediately!
