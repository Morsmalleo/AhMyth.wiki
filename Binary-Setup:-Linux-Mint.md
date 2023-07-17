<p align="center">
  <img width="1280" height="560" src="https://github.com/Morsmalleo/AhMyth/blob/master/.github/IMG/Mint-Logo.jpeg">
</p>

## <div align="center"><ins>Prerequisites</ins></div>

- [Java 11 Development Kit](https://www.oracle.com/au/java/technologies/javase/jdk11-archive-downloads.html)
> Required for Decompiling, Building and Signing.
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

## <div align="center"><ins>Installation</ins></div>

1. Download a Binary Release for `AhMyth v1.0-beta.5` for Linux from the [Releases Section](https://github.com/Morsmalleo/AhMyth/releases/tag/v1.0-beta.5).

2. Navigate to the location of the newly Downloaded `AhMyth-Setup_amd64-Linux.deb || AhMyth-Setup_i386-Linux.deb`.

3. Install the AhMyth Application Package.
```zsh
sudo apt-get install ./AhMyth-Setup_amd64-Linux.deb
```
```zsh
sudo apt-get install ./AhMyth-Setup_i386-Linux.deb
```
4. Launch AhMyth from the Applications Menu or use the terminal command below.
```bash
sudo ahmyth --no-sandbox
```

<br>
</br>

## <div align="center"><ins>Information</ins></div>
- if any problems with the Linux Binaries for Linux Mint arise then please open an issue ticket immediately

- This setup Guide was written for Linux Mint, a derivative of Ubuntu GNU/Linux (which is in turn a derivative of Debian GNU/Linux)

