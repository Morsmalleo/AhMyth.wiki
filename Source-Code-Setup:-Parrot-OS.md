<p align="center">
  <img width="1280" height="560" src="https://github.com/Morsmalleo/AhMyth/blob/master/.github/IMG/ParrotOS-Logo.jpeg">
</p>

## <div align="center"><ins>Prerequisites</ins></div>

- [Java 11 Development Kit](https://www.oracle.com/au/java/technologies/javase/jdk11-archive-downloads.html)
> Required for Decompiling, Building and Signing.
```zsh
sudo apt-get install openjdk-11-jdk* -y
```
#
- [NodeJS & npm](https://nodejs.org/en/download/package-manager/)
> Required to run the Application.
```zsh
sudo apt-get install openjdk-11-jdk* -y
```
#
- [Zipalign](https://developer.android.com/studio/command-line/zipalign)
> Required for Signing
>> 32bit Linux Only
```zsh
sudo apt-get install zipalign -y
```

<br>
</br>

## <div align="center"><ins>Optional Prerequisites</ins></div>
- [Git](https://git-scm.com/download/linux)
> Required for Git Cloning
```zsh
sudo apt-get install git -y
```

<br>
</br>

## <div align="center"><ins>Auto Installation</ins></div>

1. Download a copy of the AhMyth source code as a `.zip` archive or use `git clone` to obtain a copy.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```
#
2. Open up a New terminal (or use your current terminal if you used `git clone`) and change directories to the `AhMyth/AhMyth-Server` directory
```zsh
cd path/to/AhMyth/AhMyth-Server
```
#
3. Run the `autoinstall_linux` file
```zsh
sudo ./autoinstall_linux
```
#
4. Launch AhMyth using either the System Shortcut command below created by the installer, or by running the `start_linux` file.
```zsh
ahmyth
```
```bash
./start_linux
```

<br>
</br>

## <div align="center"><ins>Manual Installation</ins></div>

1. Download a copy of the AhMyth source code as a `.zip` archive or use `git clone` to obtain a copy.
```zsh
git clone https://GitHub.com/Morsmalleo/AhMyth
```
#
2. Open up a New terminal (or use your current terminal if you used `git clone`) and change directories to the `AhMyth/AhMyth-Server` directory
```zsh
cd path/to/AhMyth/AhMyth-Server
```
#
3. Install electron v11.0.0 locally inside the `AhMyth-Server` directory using `npm`
```zsh
npm install electron@11.0.0
```
#
4. Launch AhMyth using `npm` or by running `start_linux` file.
```zsh
npm start
```
```zsh
npx electron ./app --no-sandbox start
```
```bash
./start_linux
```

<br>
</br>

## <div align="center"><ins>Information</ins></div>
- This setup Guide was written for Parrot OS, a Penetration Testing derivative of Debian GNU/Linux and competitor to Kali Linux.