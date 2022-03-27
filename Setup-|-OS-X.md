# SETUP GUIDE | OS X

## Prerequisites

Before you install AhMyth make sure you have the following prerequisites for AhMyth on Mac OS X

- HomeBrew
- Java11
- npm & NodeJS
#
## Install HomeBrew

1. Install Homebrew with below command


    $ /bin/bash -c “$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"


2. Update homebrew with the below command

     $ brew update
#
## Install Java11

1. Install Java11 with HomeBrew using the following command

     $ brew install java11

2. Symlink Java11 with the below command, If you skip this step the system won’t be able to find a java runtime for you to use.

     $ sudo ln -sfn /usr/local/opt/openjdk@11/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-11.jdk

6. If you see something similar to the example below after typing the command with the version flag, then you’re good to go!

    $ java --version
openjdk 11.0.10 2021-01-19
OpenJDK Runtime Environment (build 11.0.10+9)
OpenJDK 64-Bit Server VM (build 11.0.10+9, mixed mode)



