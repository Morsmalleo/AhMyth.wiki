<p align="center">
<img src="https://github.com/Morsmalleo/AhMyth/blob/master/.github/IMG/macOS-logo.jpeg" alt="macOS logo" />
</p>

#
## <div align="center"><ins>Prerequisites</ins></div>
- BSD findUtils
> Required for using the **Binding Features**
>> Installed by default for every macOS release
#
- [Xcode CLI Tools](https://mac.install.guide/commandlinetools/index.html)
> Required for installing software via the bash terminal
```bash
xcode-select --install
```
#
- [Homebrew](https://brew.sh/)
> Required for installing Homebrew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"; brew update; brew analytics off
```
#
- [NodeJS & npm](https://formulae.brew.sh/formula/node#default)
> Required to run and use the Application
```bash
brew install node
```
#
- [Java Development Kit v11.0.16.1](https://formulae.brew.sh/formula/openjdk@11#default)
> Required for Decompiling, Building and Signing
```bash
brew install java11
```

<br>


## <div align="center"><ins>Optional Prerequisites</ins></div>
- [Git](https://git-scm.com/download/mac)
> Required for Git Cloning 
>> Most likely Installed by default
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

1. Download the AhMyth source code as a `.zip` file,
or use Git Clone to obtain a copy.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```
02. **Open a new terminal (or use your current terminal if you used Git Clone) and install the electron v11.5.0 globally using the `-g` flag**
```
npm install -g electron@11.5.0
```
03. Change Directories to the `AhMyth Server` directory.
```zsh
cd path/to/AhMyth/AhMyth-Server
```
04. **Start AhMyth**
```
npm start
```
## <div align="center"><ins>Information</ins></div>

- If you experience any problems with AhMyth on macOS open an issue ticket about it immediately!

- This guide was written for macOS, Catalina through Monterey.

