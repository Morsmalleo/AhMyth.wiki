![Mint-logo](https://github.com/Morsmalleo/AhMyth/blob/master/.github/IMG/Mint-Logo.jpeg)
#

## <div align="center">Announcement</div>
This will be removed soon as Linux Mint has officially become Obselete thanks to *Ubuntu Cinnamon*, sorry for any inconvenience.
#

## <div align="center"><ins>Prerequisites</ins></div>

- [Java 11.0.16.1 Development Kit](https://www.oracle.com/au/java/technologies/javase/jdk11-archive-downloads.html)
> Required for Decompiling, Building and Signing.
```zsh
sudo apt-get install openjdk-11-jdk* -y
```
#
- [GNU findUtils](https://ftp.gnu.org/gnu/findutils/?C=M;O=D)
> Required for the **Binding** feature
>> Installed By Default for all GNU/Linux Distro's
```zsh
sudo apt-get install findutils* -y
```
#
- [Zipalign](https://developer.android.com/studio/command-line/zipalign)
> Required for Signing
>> 32bit Linux Only
```zsh
sudo apt-get install zipalign -y
```
#

<br>
</br>

## <div align="center"><ins>Installation</ins></div>

1. Download a Binary Release for `AhMyth v1.0-beta.4` for Linux from the [Releases Section](https://github.com/Morsmalleo/AhMyth/releases/tag/v1.0-beta.4).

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
#

<br>
</br>

## <div align="center"><ins>Information</ins></div>
- if any problems with the Linux Binaries for Linux Mint arise then please open an issue ticket immediately

- This setup Guide was written for Linux Mint, a derivative of Ubuntu GNU/Linux (which is in turn a derivative of Debian GNU/Linux)

