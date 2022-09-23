Table of Errors
===============
All fixes for these errors must be run inside of the `Linux Terminal Wrapper` or the `GitBash command prompt` over the `AhMyth-Server` directory!
<!--ts-->

   * [Terminal Errors + Fixes](#terminal-errors--fixes)
      * [Running as root without --no-sandbox is not permitted](#running-as-root-without---no-sandbox-is-not-supported)
      * [libva error: vaGetDriverNameByIndex() failed with unknown libva error, driver_name = (null)](#libva-error-vagetdrivernamebyindex-failed-with-unknown-libva-error-driver_name--null)
      * [libva error: /usr/lib/x86_64-linux-gnu/dri/iHD_drv_video.so init failed](#libva-error-usrlibx86_64-linux-gnudriihd_drv_videoso-init-failed)
      * [sandbox_linux.cc(377) InitializeSandbox() called with multiple threads in process gpu-process](#sandbox_linuxcc377-initializesandbox-called-with-multiple-threads-in-process-gpu-process)
   * [Usage & GUI Errors + Fixes](#usage--gui-errors--fixes)
      * [Broken AhMyth Interface](#broken-ahmyth-interface)
      * [Adding source ip:port failed](#adding-source-ipport-failed)
      * [Decompiling Failed](#decompiling-failed)
      * [Reading Launcher Activity Failed](#reading-launcher-activity-failed)
      * [Cannot find the launcher activity, try the other binding method](#cannot-find-the-launcher-activity-try-the-other-binding-method)
      * [Building Failed](#building-failed)
      * [Signing Failed](#signing-failed)

<!--te-->
#

Terminal Errors + Fixes
=======================
*Running as root without --no-sandbox is not supported*
---------------------------------------

This happens because you are trying to start AhMyth as root, and by default electron does not allow applications to start as root outside of the chrome-sandbox for security reasons.

To run AhMyth as root out of the chrome sandbox, run the following command;

    $ npx electron ./app --no-sandbox start
#

*libva error: vaGetDriverNameByIndex() failed with unknown libva error, driver_name = (null)*
---------------------------------------

This is happening because you are running the wrong electron version, you must obtain electron v11.5.0! Recent versions of electron have problems being run in virtual machines hence why AhMyth needs electron v11.5.0 to operate properly, run the command below to fix the issue

    $ npm uninstall electron && npm uninstall -g electron && npm install -g electron@11.5.0
#

*sandbox_linux.cc(377)] InitializeSandbox() called with multiple threads in process gpu-process*
---------------------------------------

This usually happens when you have two electron installations trying to start one application, hence the error message being printed in the terminal;

    InitializeSandbox() called with multiple threads in process gpu-process

With AhMyth, you most likely have electron installed globally as well as locally inside the `AhMyth/AhMyth-Server` directory which means there will be a *node_modules* folder located inside the `AhMyth/AhMyth-Server` directory. 

You have two options from here, 

either remove electron globally with;
    
    sudo npm uninstall -g electron

or you may choose to remove electron locally with;

    rm -rf AhMyth/AhMyth-Server/node_modules

Removing either one will fix the problem, but it is recommended that you remove electron locally by removing the *node_modules* folder, instead of removing electron globally.
#

*libva error: /usr/lib/x86_64-linux-gnu/dri/iHD_drv_video.so init failed*
------------------------------------
This error is seen a lot when it comes to using a more recent version of electron in Virtual Machines, when facing this terminal error, you will also experience a broken AhMyth interface. 

Users facing this error will need to refer to the [libva error: vaGetDriverNameByIndex error fix](https://github.com/Morsmalleo/AhMyth/wiki/Page-5.-Troubleshoot#libva-error-vagetdrivernamebyindex-failed-with-unknown-libva-error-driver_name--null) 
in order to resolve it until I can figure out what causes the error so it can be fixed.
#

Usage & GUI Errors + Fixes
==========================
*Broken AhMyth Interface*
-------------------------

This usually happens because of three reasons 

A. You have the wrong electron version installed in which case you need to refer to the [libva error: vaGetDriverNameByIndex error fix](https://github.com/Morsmalleo/AhMyth/wiki/Page-5.-Troubleshoot#libva-error-vagetdrivernamebyindex-failed-with-unknown-libva-error-driver_name--null)

B. You have two electron installations trying to start AhMyth, in which case you need to refer to the [sandbox_linux.cc error fix](#sandbox_linuxcc377-initializesandbox-called-with-multiple-threads-in-process-gpu-process)

C. You are running a more recent version of electron inside a Virtual Machine, in which case you'll need to refer to the [libva error: vaGetDriverNameByIndex error fix](https://github.com/Morsmalleo/AhMyth/wiki/Page-5.-Troubleshoot#libva-error-vagetdrivernamebyindex-failed-with-unknown-libva-error-driver_name--null)
#

*Adding source ip:port failed*
------------------------------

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
--------------------

This isn't a problem with AhMyth, it's a problem with [Apktool](https://GitHub.com/iBotPeaches/Apktool) as well as the APK it's being used on. 

Most of the time this happens when you are trying to decompile an APK that is obfuscated or protected, other times the problem is related to Apktool.

Make a copy of the following files from the `AhMyth/AhMyth-Server/app/app/Factory/` directory and paste them to your desktop;

- apktool.jar

Now copy the APK that you tried to bind with to your desktop and run the following command

    $ java -jar apktool.jar d your.apk

This will determine why the decompile process fails, whatever the error with Decompiling is, just open an issue ticket about it.
#

*Reading Launcher Activity Failed*
----------------------------------

This happens on *The Launch* Binding option because the Launchable Activity for the Original APK being bound, has been found by reading the original APK's manifest, but cannot be found in anywhere in the Smali directory, indicating that it's located in one of the "Smali_classes" folders, so it fails to read the launcher activity. 

There's nothing you can do about this other than wait for it to be updated and stabilised, all you can do is use *The Boot* method until it gets fixed.
#

*Cannot find the launcher activity, try the other binding method*
---------------------------------------

Similar to the problem above, however this error happens when AhMyth tries to read the manifest of the original APK in order to find a Smali point to inject its hook, but unfortunately cannot find a Smali point to hook at all from reading the said manifest, therefore it doesn't bother searching for it, so when that happens that means that AhMyth *"Cannot find the launcher activity"* and you should *"try the other binding method*" instead for a workaround. 
#

*Building Failed*
-----------------
This happens because of a few reasons

1. You are running the wrong Java version, when you should be running Java 11.

If this is the case then run the commands below to fix the problem 

    apt-get install openjdk-11-jdk* openjdk-11-jre* -y && update-alternatives --config java 

2. You have a broken java installation

If this is the case then you'll need to fix it yourself as this is problem that's not related to AhMyth but your OS.

3. Apktool can't build the decompiled APK for some reason

If AhMyth has managed to reach the Building Phase, then it will have left a decompiled APK folder behind with all of AhMyth's files inside of it ready to go but Apktool won't build it for some reason, to determine why this happens, run Apktool on the decompiled APK left behind by AhMyth by using the command

    java -jar apktool.jar b path/to/bound/decompiled/APK/ -o Ahmyth.apk

This will tell me what's going wrong so post the error code that Apktool gives you in an issue ticket.
#


*Signing Failed*
----------------

Pretty much the same reasons as above save for one other reason, but the reasons this happens are the following

1. You are running the wrong Java version, when you should be running Java 11.

If this is the case then run the commands below to fix the problem 

    apt-get install openjdk-11-jdk* openjdk-11-jre* -y && update-alternatives --config java 

2. You don't have zipalign installed

If this is the case then run the command below to fix the issue, zipalign is required because the new signer for AhMyth requires zipalign to operate properly.

    apt-get install zipalign* -y

3. You have a broken java installation

If this is the case then you'll need to fix it yourself as this is problem that's not related to AhMyth but your OS.