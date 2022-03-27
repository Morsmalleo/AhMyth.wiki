## Install HomeBrew
Step 1: Install & Update Homebrew with the following commands;

    $ /bin/bash -c “$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)”
    $ brew update
#
## Install Java11
Step 1: Install Java11 using HomeBrew with the following commands;

    $ brew install java11

Step 2: Symlink Java11, If you skip this step the system won’t be able to find a java runtime for you to use, run the following command to symlink java11;

    $ sudo ln -sfn /usr/local/opt/openjdk@11/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-11.jdk

Step 3: If you see something similar after typing the command with the version flag you’re good to go!

    $ java --version

    openjdk 11.0.10 2021-01-19
    OpenJDK Runtime Environment (build 11.0.10+9)
    OpenJDK 64-Bit Server VM (build 11.0.10+9, mixed mode)
#
## Install npm, NodeJS & git

Install npm and nodejs with the following commands

    $ brew install node
    $ brew install npm
    $ brew install git
#
## Setup




