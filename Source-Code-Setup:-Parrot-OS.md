![ParrotOS-logo](https://github.com/Morsmalleo/AhMyth/blob/master/.github/IMG/ParrotOS-Logo.jpeg)
#

## <div align="center"><ins>Prerequisites</ins></div>

- [Java 11.0.16.1 Development Kit](https://www.oracle.com/au/java/technologies/javase/jdk11-archive-downloads.html)
> Required for Decompiling, Building and Signing.
```bash
sudo apt-get install openjdk-11-jdk* -y
```
#
- [NodeJS & npm](https://nodejs.org/en/download/package-manager/)
> Required to run the Application.
```bash
sudo apt-get install openjdk-11-jdk* -y
```
#
- [GNU findUtils](https://ftp.gnu.org/gnu/findutils/?C=M;O=D)
> Required for the **Binding** feature
>> Installed By Default for all GNU/Linux Distro's
```bash
sudo apt-get install findutils* -y
```
#
- [Zipalign](https://developer.android.com/studio/command-line/zipalign)
> Required for Signing
>> 32bit Linux Only
```bash
sudo apt-get install zipalign -y
```
#

<br>
</br>

## <div align="center"><ins>Optional Prerequisites</ins></div>
- [Git](https://git-scm.com/download/linux)
> Required for Git Cloning
```bash
sudo apt-get install git -y
```
#

<br>
</br>

## <div align="center"><ins>Auto Installation</ins></div>

1. Download a copy of the AhMyth source code as a `.zip` archive or use `git clone` to obtain a copy.
```bash
git clone https://GitHub.com/Morsmalleo/AhMyth
```
#
2. Open up a New terminal (or use your current terminal if you used `git clone`) and change directories to the `AhMyth/AhMyth-Server` directory
```bash
cd path/to/AhMyth/AhMyth-Server
```
#
3. Run the `autoinstall` file
```bash
sudo ./autoinstall
```
#
4. Launch AhMyth using either the System Shortcut command below created by the installer, or by using the Launcher in the Applications Menu.
```bash
ahmyth
```
#

<br>
</br>

## <div align="center"><ins>Manual Installation</ins></div>

1. Download a copy of the AhMyth source code as a `.zip` archive or use `git clone` to obtain a copy.
```bash
git clone https://GitHub.com/Morsmalleo/AhMyth
```
#
2. Open up a New terminal (or use your current terminal if you used `git clone`) and change directories to the `AhMyth/AhMyth-Server` directory
```bash
cd path/to/AhMyth/AhMyth-Server
```
#
3. Install electron v11.0.0 locally inside the `AhMyth-Server` directory using `npm`
```bash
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
#

<br>
</br>

## <div align="center"><ins>Information</ins></div>
- if any problems with the Linux Binaries for Parrot arise then please open an issue ticket immediately.

- This setup Guide was written for Parrot OS, a Penetration Testing derivative of Debian GNU/Linux and competitor to Kali Linux.