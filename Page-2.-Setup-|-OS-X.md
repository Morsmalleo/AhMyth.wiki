# Prerequisites
- [Xcode Command Line Tools](https://mac.install.guide/commandlinetools/4.html)
```bash
xcode-select --install
```
- [Homebrew](https://brew.sh/)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" && brew analytics off
```
- [Git for MacOS](https://formulae.brew.sh/formula/git#default) - (Should come with Homebrew)
```bash
brew install git
```
- [NodeJS & npm](https://formulae.brew.sh/formula/node#default)
```bash
brew install node
```
---------------------------
- [Java 11 Development Kit](https://formulae.brew.sh/formula/openjdk@11#default)
```bash
brew install java11
```
- Symlink Java11 After it's Installation
```bash
sudo ln -sfn /usr/local/opt/openjdk@11/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-11.jdk
```
---------------------------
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