<p align="center">
  <img width="1280" height="560" src="https://github.com/Morsmalleo/AhMyth/blob/master/.github/IMG/Windows-logo.jpg">
</p>

## <div align="center"><ins>Prerequisites</ins></div>

- [Java 11 Development Kit](https://www.oracle.com/au/java/technologies/javase/jdk11-archive-downloads.html)
> Required for Decompiling, Building and Signing.
#
- [NodeJS & *npm*](https://nodejs.org/en/download/)
> Required to run the Application.

<br>
</br>

## <div align="center"><ins>Optional Prerequisites</ins></div>
- [Git](https://gitforwindows.org/)
> Required for Git Cloning

<br>
</br>

## <div align="center"><ins>Installation</ins></div>

1. Download a copy of the AhMyth source code as a `.zip` archive or use `git clone` to obtain a copy.
```bash
git clone https://GitHub.com/Morsmalleo/AhMyth
```
#
2. Open *"File Browser"* or use PowerShell/Command Prompt, and change directories to the `AhMyth/AhMyth-Server` directory.
- PowerShell
```ps
set-location path/to/AhMyth/AhMyth-Server
```
- Command Prompt
```cmd
cd path/to/AhMyth/AhMyth-Server
```
#
3. Double Click & Run the `autoinstall_win.bat` file to install *electron v11.5.0* if you are using a file browser, or if you're using PowerShell or Command Prompt you can install electron yourself.
```
npm install electron@11.5.0
```
#
4. Double Click & Run the `start_win.bat` file if you're using the *File Browser* to start AhMyth, or launch AhMyth from the Command Line using `npm`.
```bash
npm start
```
```bash
npx electron ./app --no-sandbox start
```

<br>
</br>

## <div align="center"><ins>Information</ins></div>

- This Setup guide was written for Windows 7 SP 1 through Windows 11.
