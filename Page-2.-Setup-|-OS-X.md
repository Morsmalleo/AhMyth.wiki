# Prerequisites
- [Homebrew](https://brew.sh/)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
- [NodeJS & npm](https://treehouse.github.io/installation-guides/mac/node-mac.html)
```bash
brew update && brew install node
```
- [Java 11 Development Kit](https://medium.com/@kirebyte/using-homebrew-to-install-java-jdk11-on-macos-2021-4a90aa276f1c)
```bash
brew install java11
```
- [Git for MacOS](https://www.atlassian.com/git/tutorials/install-git)
```bash
brew install git
```
- [Zipalign for OS X](https://github.com/maoxm/zipalign)
(Wait for this one, I'm doing research on how to install zipalign for OSX, hopefully we shouldn't need it because the Signer already has zipalign)

#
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
cd AhMyth/AhMyth-Server
```
> 04. Start AhMyth
```
npm start
```
#
## Automatic Installation
- Coming soon!