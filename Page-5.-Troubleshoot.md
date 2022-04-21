<!--ts-->
   * [Running as root without --no-sandbox is not permitted](#running-as-root-without---no-sandbox-is-not-supported)
   * [libva error: vaGetDriverNameByIndex() failed with unknown libva error, driver_name = (null)](#libva-error-vagetdrivernamebyindex-failed-with-unknown-libva-error-driver_name--null--broken-interface)
   * [sandbox_linux.cc(377)](#sandbox_linuxcc377-initializesandbox-called-with-multiple-threads-in-process-gpu-process)
   * [Broken AhMyth Interface](#broken-ahmyth-interface)
   * [Adding source ip:port failed](#adding-source-ipport-failed)
   * [Decompiling Failed](#decompiling-failed)
   * [Reading Launcher Activity Failed](#reading-launcher-activity-failed)
   * [Cannot find the launcher activity, try the other binding method]()
   * [Building Failed]()
   * [Signing Failed]()

<!--te-->



Having errors with AhMyth is most likely something that most AhMyth users are familiar with, this Wiki page aims to troubleshoot those errors in order to help people understand why they are happening so they can fix them.

Known Issues
============
Terminal Errors
---------------
- `Running as root without '--no-sandbox' is not supported`
- `libva error: vaGetDriverNameByIndex() failed with unknown libva error, driver_name = (null)`
- `sandbox_linux.cc(377)] InitializeSandbox() called with multiple threads in process gpu-process`
#
GUI Errors
----------
- `Broken AhMyth Interface`
- `Adding source ip:port failed`
- `Decompiling Failed`
- `Reading Launcher Activity Failed`
- `Cannot find the launcher activity, Try the other binding method`
- `Building Failed`
- `Signing Failed`

Solutions
=========

*Running as root without --no-sandbox is not supported*
=====================================
This happens because you are trying to start AhMyth as root, and by default electron does not allow applications to start as root outside of the chrome-sandbox for security reasons.

To run AhMyth as root just run the following command

    $ npx electron ./app --no-sandbox start
#

*libva error: vaGetDriverNameByIndex() failed with unknown libva error, driver_name = (null)* + *broken interface*
======================================
This is happening because you are running the wrong electron version, AhMyth needs electron v9.4.4 to operate properly, run the command below to fix the issue

    $ npm uninstall electron && npm uninstall -g electron && npm install -g electron@9.4.4
#

*sandbox_linux.cc(377)] InitializeSandbox() called with multiple threads in process gpu-process*
=======================================
This usually happens when you have two electron installations trying to start one application, hence the error message being printed in the terminal;

    InitializeSandbox() called with multiple threads in process gpu-process

With AhMyth, you most likely have electron installed globally as well as locally inside the `AhMyth/AhMyth-Server` directory which means there will be a *node_modules* folder located inside the `AhMyth/AhMyth-Server` directory. 

You have two options from here, 

either remove electron globally with;
    
    sudo npm uninstall -g electron@9.4.4

or you may choose to remove electron locally with;

    rm -rf AhMyth/AhMyth-Server/node_modules

Removing either one will fix the problem
#

*Broken AhMyth Interface*
=========================
This usually happens because of two reasons 

A. You have the wrong electron version installed in which case you need to remove it and install the corrected version with 

    sudo npm uninstall -g electron && sudo npm install -g electron@9.4.4

B. You have two electron installations trying to start AhMyth, in which case you need to refer to the [sandbox_linux.cc error fix](https://github.com/Morsmalleo/AhMyth/wiki/Page-5.-Troubleshoot/_edit#sandbox_linuxcc377-initializesandbox-called-with-multiple-threads-in-process-gpu-process)
#

*Adding source ip:port failed*
=============================
This is happening due to 4 reason.

01. User has installed AhMyth as root user and has launched AhMyth as regular user

02. User installed AhMyth as regular user and is launching AhMyth as root user

03. User installed AhMyth as root to regular user home instead of root user home

04. User installed AhMyth as regular user to the root user home instead of the regular user home

Remove AhMyth completely and follow the setup wiki based on your OS to fix this problem.

If the problem still persists the run this command to see if it fixes your problem, if it doesn't then open an issue ticket.

    $ sudo chmod -R a+rwX /path/to/AhMyth
#

*Decompiling Failed*
===================

This isn't a problem with AhMyth, it's a problem with [Apktool](https://GitHub.com/iBotPeaches/Apktool) as well as the APK it's being used on. 

Most of the time this happens when you are trying to decompile an APK that is obfuscated or protected, other times the problem is related to Apktool.

Make a copy of the following files from the `AhMyth/AhMyth-Server/app/app/Factory/` directory and paste them to your desktop;

- apktool.jar

Now copy the APK that you tried to bind with to your desktop and run the following command

    $ java -jar apktool.jar d your.apk

This will determine why the decompile process fails, whatever the error with Decompiling is, just open an issue ticket about it.
#

*Reading Launcher Activity Failed*
=================================

This happens on *The Launch* Binding option because the Launchable Activity for the Original APK being bound, has been found by reading the original APK's manifest, but cannot be found in anywhere in the Smali directory, indicating that it's located in one of the "Smali_classes" folders, so it fails to read the launcher activity. 

There's nothing you can do about this other than wait for it to be updated and stabilised, all you can do is use *The Boot* method until it gets fixed.
#

*Cannot find the launcher activity, try the other binding method*
=======================================
Similar to the problem above, however this error happens when AhMyth tries to read the manifest of the original APK in order to find a Smali point to inject its hook, but unfortunately cannot find a Smali point to hook at all from reading the said manifest, therefore it doesn't bother searching for it, so when that happens that means that AhMyth *"Cannot find the launcher activity"* and you should *"try the other binding method*" instead for a workaround. 

I haven't seen this problem arise for a while, the only reason it was happening in the older versions was due to the author leaving typos in the coding, ever since fixing them, I haven't seen this error occur, but if it does occur there's not much you can do at all other than use *The Boot* method.

If it does occur open an issue ticket about it and I'll get to work on fixing it.
#

*Building Failed*
=================
This happens because of a few reasons

1. You are running the wrong Java version, when you should be running Java 11.

If this is the case then run the commands below to fix the problem 

    apt-get install openjdk-11-jdk* openjdk-11-jre* -y && update-alternatives --config java 
--------------------------------------

2. You have a broken java installation

If this is the case then you'll need to fix it yourself as this is problem that's not related to AhMyth but your OS.

--------------------------------------

3. Apktool can't build the decompiled APK for some reason

If AhMyth has managed to reach the Building Phase, then it will have left a decompiled APK folder behind with all of AhMyth's files inside of it ready to go but Apktool won't build it for some reason, to determine why this happens, run Apktool on the decompiled APK left behind by AhMyth by using the command

    java -jar apktool.jar b path/to/bound/decompiled/APK/ -o Ahmyth.apk

This will tell me what's going wrong so post the error code that Apktool gives you in an issue ticket.
#


*Signing Failed*
================

Pretty much the same reasons as above save for one other reason, but the reasons this happens are the following

1. You are running the wrong Java version, when you should be running Java 11.

If this is the case then run the commands below to fix the problem 

    apt-get install openjdk-11-jdk* openjdk-11-jre* -y && update-alternatives --config java 
--------------------------------------

2. You have a broken java installation

If this is the case then you'll need to fix it yourself as this is problem that's not related to AhMyth but your OS.

--------------------------------------

3. You don't have zipalign installed

If this is the case the run command, as the new signer for AhMyth requires zipalign to operate properly.

    apt-get install zipalign* -y