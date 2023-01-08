## <div align="center"><ins>Table of Errors</ins></div>

All fixes for these errors must be run inside of the `Linux Terminal`, `macOS Terminal`, `Command Prompt` or `Powershell` over the `AhMyth/AhMyth-Server` directory!
<!--ts-->

   * [Errors & Fixes](#terminal-errors--fixes)
      * [Running as root without --no-sandbox is not permitted](#running-as-root-without---no-sandbox-is-not-supported)
      * [libva error: vaGetDriverNameByIndex() failed with unknown libva error, driver_name = (null)](#libva-error-vagetdrivernamebyindex-failed-with-unknown-libva-error-driver_name--null)
      * [libva error: /usr/lib/x86_64-linux-gnu/dri/iHD_drv_video.so init failed](#libva-error-usrlibx86_64-linux-gnudriihd_drv_videoso-init-failed)
      * [sandbox_linux.cc(377) InitializeSandbox() called with multiple threads in process gpu-process](#sandbox_linuxcc377-initializesandbox-called-with-multiple-threads-in-process-gpu-process)
      * [Broken AhMyth Interface](#broken-ahmyth-interface)
      * [Adding source ip:port failed](#adding-source-ipport-failed)
      * [Decompiling Failed](#decompiling-failed)
      * [Reading Launcher Activity Failed](#reading-launcher-activity-failed)
      * [Cannot Find the Launcher Activity in the Manifest, Please use the "On Boot" Method to use This APK as a Template ](#cannot-find-the-launcher-activity-in-the-manifest-please-use-the-on-boot-method-to-use-this-apk-as-a-template)
      * [Building Failed](#building-failed)
      * [Signing Failed](#signing-failed)

<!--te-->
#

# <div align="center"><ins> Errors & Fixes</ins></div>

## <div align="center"><ins>Running as root without --no-sandbox is not supported</ins></div>

This happens because you are trying to start AhMyth as root, and by default electron does not allow applications to start as root outside of the chrome-sandbox for security reasons.

To run AhMyth as root out of the chrome sandbox, run the following command;
```bash
npx electron ./app --no-sandbox start
```

<br></br>

## <div align="center"><ins>libva error: vaGetDriverNameByIndex() failed with unknown libva error, driver_name = (null)</ins></div>

This error is usually seen when running recent versions of electron in Virtual Machines, AhMyth needs electron v11.5.0 to operate properly both on Host and Virtual PC OS's, run the command below to fix the issue
```bash
npm uninstall electron; npm uninstall -g electron; npm install -g electron@11.5.0
```
```bash
npm uninstall electron; npm uninstall -g electron; npm install -g electron@11.0.0
```

<br></br>

## <div align="center"><ins>sandbox_linux.cc(377)] InitializeSandbox() called with multiple threads in process gpu-process</ins></div>

This usually happens when you have two electron installations trying to start one application, hence the error message being printed in the terminal;
```bash
InitialiseSandbox() called with multiple threads in process gpu-process
```
With AhMyth, you most likely have electron installed globally as well as locally inside the `AhMyth/AhMyth-Server` directory which means there will be a *node_modules* folder located inside the `AhMyth/AhMyth-Server` directory. 

You have two options from here, 

either remove electron globally with;
```bash
sudo npm uninstall -g electron
```
or you may choose to remove electron locally with;
```bash
rm -rf AhMyth/AhMyth-Server/node_modules
```
Removing either one will fix the problem, but it is recommended that you remove electron locally by removing the *node_modules* folder, instead of removing electron globally.

<br></br>

## <div align="center"><ins>libva error: /usr/lib/x86_64-linux-gnu/dri/iHD_drv_video.so init failed</ins></div>

This error is seen a lot when it comes to using a more recent version of electron in Virtual Machines, when facing this terminal error, you will also experience a broken AhMyth interface. 

Users facing this error will need to refer to the [libva error: vaGetDriverNameByIndex error fix](https://github.com/Morsmalleo/AhMyth/wiki/Page-5.-Troubleshoot#libva-error-vagetdrivernamebyindex-failed-with-unknown-libva-error-driver_name--null) 
in order to resolve it until I can figure out what causes the error so it can be fixed.

<br></br>

## <div align="center"><ins>Broken AhMyth Interface</ins></div>

This usually happens because of three reasons 

A. You have the wrong electron version installed in which case you need to refer to the [libva error: vaGetDriverNameByIndex error fix](https://github.com/Morsmalleo/AhMyth/wiki/Page-5.-Troubleshoot#libva-error-vagetdrivernamebyindex-failed-with-unknown-libva-error-driver_name--null)

B. You have two electron installations trying to start AhMyth, in which case you need to refer to the [sandbox_linux.cc error fix](#sandbox_linuxcc377-initializesandbox-called-with-multiple-threads-in-process-gpu-process)

C. You are running a more recent version of electron inside a Virtual Machine, in which case you'll need to refer to the [libva error: vaGetDriverNameByIndex error fix](https://github.com/Morsmalleo/AhMyth/wiki/Page-5.-Troubleshoot#libva-error-vagetdrivernamebyindex-failed-with-unknown-libva-error-driver_name--null)

<br></br>

## <div align="center"><ins>Adding source ip:port failed</ins></div>

This is happening due to 4 reason.

01. User has installed AhMyth as root user and has launched AhMyth as regular user

02. User installed AhMyth as regular user and is launching AhMyth as root user

03. User installed AhMyth as root to regular user home instead of root user home

04. User installed AhMyth as regular user to the root user home instead of the regular user home

Remove AhMyth completely and follow the setup wiki based on your OS to fix this problem.

If the problem still persists the run this command to see if it fixes your problem, if it doesn't then open an issue ticket.
```bash
$ sudo chmod -R a+rwX /path/to/AhMyth
```
<br></br>

## <div align="center"><ins>Decompiling Failed</ins></div>

This isn't a problem with AhMyth, it's a problem with [Apktool](https://GitHub.com/iBotPeaches/Apktool) as well as the APK it's being used on. 

Most of the time this happens when you are trying to decompile an APK that is obfuscated or protected, other times the problem is related to Apktool.

The error log file generated by a failed Decompiling Process will determine why Decompiling fails, they are generated in the `Logs` folder, whatever the error with Decompiling is in the log file, just copy it and open an issue ticket about it.

<br></br>

## <div align="center"><ins>Reading Launcher Activity Failed</ins></div>

This happens on *The Launch* Binding option because the Launchable Activity for the Original APK being bound, has been found by reading the original APK's manifest, but cannot be found in anywhere in the Smali directory, indicating that it's located in one of the "Smali_classes" folders, so it fails to read the launcher activity. 

There's nothing you can do about this other than wait for it to be updated and stabilised, all you can do is use *The Boot* method until it gets fixed.

<br></br>

## <div align="center">Cannot Find the Launcher Activity in the Manifest, Please use the "On Boot" Method to use this APK as a Template</ins></div>

Similar to the problem above, however this error happens when AhMyth tries to read the manifest of the original APK in order to find a Smali point to inject its hook, but unfortunately cannot find a Smali point to hook at all from reading the said manifest, therefore it doesn't bother searching for it, so when that happens that means that AhMyth *"Cannot find the launcher activity"* and you should *"try the other binding method*" instead for a workaround. 

<br></br>

## <div align="center"><ins>Building Failed</ins></div>

This happens because of a few reasons, see below for more information.

1. You are running the wrong Java version, when you should be running Java 11.

If this is the case then run the commands below to fix the problem
```bash
apt-get install openjdk-11-jdk* openjdk-11-jre* -y && update-alternatives --config java
```
#
2. This should be done automatically, but just in case it's not, you may need to empty the framework directory for AhMyth's Apktool
```bash
java -jar path/to/AhMyth/AhMyth-Server/app/app/Factory/./apktool.jar empty-framework-dir --force
```
#
3. You have a broken java installation

If this is the case then you'll need to fix it yourself as this is problem that's not related to AhMyth but your OS.
#
4. AhMyth can't build the APK because Apktool is throwing an `Unsigned Short Value error` in which case you'll need to use another APK as a Template until further updates are implemented to fix this.

<br></br>

## <div align="center"><ins>Signing Failed</ins></div>

Pretty much the same reasons as above save for one other reason, but the reasons this happens are the following

1. You are running the wrong Java version, when you should be running Java 11.

If this is the case then run the commands below to fix the problem 

    apt-get install openjdk-11-jdk* openjdk-11-jre* -y && update-alternatives --config java 
#
2. You don't have zipalign installed (32bit Linux Only)

If this is the case, then run the command below to fix the issue, zipalign is required because the new signer for AhMyth requires zipalign to operate properly.

    apt-get install zipalign* -y
#
3. You have a broken java installation

If this is the case then you'll need to fix it yourself as this is a problem that's related to your Operating System, not AhMyth.