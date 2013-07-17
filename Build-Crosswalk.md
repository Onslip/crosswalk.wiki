### Environment
Please setup the build environment:
 * [Setting up the environment for Windows](http://www.chromium.org/developers/how-tos/build-instructions-windows#TOC-Build-environment). 
 * [Setting up the environment for Linux](http://code.google.com/p/chromium/wiki/LinuxBuildInstructionsPrerequisites).
 * [Setting up the environment for Android](http://code.google.com/p/chromium/wiki/AndroidBuildInstructions#Install_prerequisites).

### Get the code
Before start, ssh key needs to be configured correctly to fetch code from github. Refering [Github help](https://help.github.com/categories/56/articles).

Crosswalk uses `gclient` to manage the code and dependencies. To get `gclient` tool, you should install [depot_tools](http://www.chromium.org/developers/how-tos/install-depot-tools).

Execute the following command to gclient auto-generate `.gclient` file.

    gclient config --name=src/xwalk ssh://git@github.com/otcshare/crosswalk.git@origin/master

At the same level of `.gclient` file, execute 

    gclient sync

to fetch all codes.

### Build Instructions
We recommend to use `ninja` as build tool. Please refer to [Ninja Build](http://code.google.com/p/chromium/wiki/NinjaBuild) to setup the environment.

We use `gyp` to generate Crosswalk projects, go to `src` directory, execute

    export GYP_GENERATORS='ninja'
    python xwalk/gyp_xwalk

To build the launcher, execute:

    ninja -C out/Release xwalk

To build the tests, execute:

    ninja -C out/Release xwalk_unittest
    ninja -C out/Release xwalk_browsertest