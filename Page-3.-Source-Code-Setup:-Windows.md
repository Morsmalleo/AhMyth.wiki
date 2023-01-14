![Windows-logo](https://github.com/Morsmalleo/AhMyth/blob/master/.github/IMG/Windows-logo.jpg)
#
## <div align="center"><ins>Prerequisites</ins></div>

- [Java Development Kit v11.0.16.1](https://www.oracle.com/au/java/technologies/javase/jdk11-archive-downloads.html)
> Required for Decompiling, Building and Signing.
#
- [NodeJS & *npm*](https://nodejs.org/en/download/)
> Required to run the Application.
#
- [Powershell](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.3)
> Required for using the Binding features
>> Installed by default since Windows 7 SP1

<br>

## <div align="center"><ins>Optional Prerequisites</ins></div>
- [Git](https://gitforwindows.org/)
> Required for Git Cloning
#

<br>
</br>

## <div align="center"><ins>Installation</ins></div>

1. Download a copy of the AhMyth source code as a `.zip` archive or use `git clone` to obtain a copy.
```bash
git clone https://GitHub.com/Morsmalleo/AhMyth
```
#
2. Open up a new PowerShell/Command Prompt (or use your current one if you used `git clone`), and change directories to the `AhMyth/AhMyth-Server` directory, or you may choose to use the *File Browser* instead.
```bash
cd path/to/AhMyth/AhMyth-Server
```
```bash
set-location path/to/AhMyth/AhMyth-Server
```
#
3. Double Click & Run the `install.bat` file to install *electron v11.5.0* or use PowerShell/Command Prompt to either run the batch installer, or install electron yourself.
```bash
./install.bat
```
```bash
npm install electron@11.5.0
```
#
4. Double Click & Run the `start.bat` file or launch AhMyth using `npm`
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

- This Setup guide was written for Windows 7 SP 1 through Windows 11.
