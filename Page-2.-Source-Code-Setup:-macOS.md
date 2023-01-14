<p align="center">
<img src="https://github.com/Morsmalleo/AhMyth/blob/master/.github/IMG/macOS-logo.jpeg" alt="macOS logo" />
</p>

#
## <div align="center"><ins>Prerequisites</ins></div>
- [Java Development Kit v11.0.16.1](https://formulae.brew.sh/formula/openjdk@11)
> Required for Decompiling, Building and Signing
```bash
brew install java11
```
#
- [NodeJS & npm](https://formulae.brew.sh/formula/node#default)
> Required to run and use the Application
```bash
brew install node
```
#
- BSD findUtils
> Required for using the **Binding Features**
>> Installed by default for every macOS release
#

<br>

## <div align="center"><ins>Optional Prerequisites</ins></div>
- [Xcode CLI Tools](https://mac.install.guide/commandlinetools/index.html)
> Required for usage of the Bash terminal such as installing Homebrew
```bash
xcode-select --install
```
#
- [Homebrew](https://brew.sh/)
> Required for installing & using Homebrew
>> Xcode CLI Tools Required
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"; brew update; brew analytics off
```
#
- [Git](https://git-scm.com/download/mac)
> Required for Git Cloning
>> Xcode CLI tools required
```bash
brew install git
```
#

#

<br>
</br>

## <div align="center"><ins>Auto Installation</ins></div>
- Coming soon!

<br>
</br>

## <div align="center"><ins>Manual Installation</ins></div>

1. Download a copy of the AhMyth source code as a `.zip` archive or use `git clone` to obtain a copy.
```bash
git clone https://GitHub.com/Morsmalleo/AhMyth
```
#
2. Open up a new terminal (or use your current terminal if you used `git clone`) and change directories to the `AhMyth/AhMyth-Server` directory
```bash
cd path/to/AhMyth/AhMyth-Server
```
#
3. Install electron v11.0.0 locally inside the `AhMyth-Server` directory using `npm`
```zsh
npm install electron@11.0.0
```
#
4. Launch AhMyth using `npm`.
```bash
npm start
```
```bash
npx electron ./app --no-sandbox start
```
## <div align="center"><ins>Information</ins></div>

- If you experience any problems with AhMyth on macOS open an issue ticket about it immediately!

- This guide was written for macOS, Catalina through Monterey.

