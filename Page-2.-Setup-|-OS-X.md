# Prerequisites
- [Xcode & Homebrew](https://brew.sh/)
```bash
xcode-select --install
```
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" && brew analytics off
```
- [Git for MacOS](https://www.atlassian.com/git/tutorials/install-git) - (Should come with Homebrew installation)
```bash
brew install git
```
- [NodeJS & npm](https://treehouse.github.io/installation-guides/mac/node-mac.html)
```bash
brew install node
```
- [Java 11 Development Kit](https://medium.com/@kirebyte/using-homebrew-to-install-java-jdk11-on-macos-2021-4a90aa276f1c)
```bash
brew install java11
```
- [Python3](https://programwithus.com/learn/python/install-python3-mac)
```bash
brew install python3
```

## Auto Installation
- Coming soon!

## Manual Installation
> 01. **Git clone the source code for AhMyth**
```
git clone https://github.com/Morsmalleo/AhMyth
```
> 02. **Install electron v11.5.0 globally using the `-g` flag**
```
npm install -g electron@11.5.0
```
> 03. Change to the `AhMyth-Server` directory
```
cd path/to/AhMyth/AhMyth-Server
```
> 04. Install the python3 requirements
```
pip3 install -r requirements.txt
```
> 05. Start AhMyth
```
npm start
```