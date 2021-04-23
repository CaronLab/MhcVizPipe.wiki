# Welcome to the MhcVizPipe (MVP) wiki!

This guide will help you install MhcVizPipe (MVP) and all its dependencies as well as start it up and
use it for the first time. We have designed 
the tool to be simple to install. Note that the installation is going to involve opening up a terminal/console 
(i.e. command line), but the things
you need to do there are pretty simple and shouldn't be too bad even if you are inexperienced using
the terminal. We will give you step-by-step help.

Note that MVP runs natively on Linux and Mac systems. If you have a Windows computer, you can follow
[these instructions](https://github.com/CaronLab/MhcVizPipe/wiki/Windows-installation) to install it using the
Windows Subsystem for Linux.

There are two ways to install MhcVizPipe:

1. You can download a portable package which contains Python and all the required dependencies. The only thing 
   you need to do is download GibbsCluster, NetMHCpan and NetMHCIIpan and extract them into a directory called "tools" 
   inside the MhcVizPipe directory. This option is completely portable, e.g. you could move the program onto 
   a USB stick and use it on any compatible system.
    - Because of system dependencies of the standalone Python distribution we are using, we cannot guarantee 
    the portable package will work on every computer. However, we have tested in Ubuntu 16.04-20.04, LinuxMint 18, 
      several versions of Mac OSX and using the Windows Subsystem for Linux, and generally have had no problems. If 
      you encounter problems, please try option 2 below.
2. Install MhcVizPipe into an existing Python environment and configure the settings to point to existing installations 
   of GibbsCluster, NetMHCpan and netMHCIIpan.
   
**Option 1** is preferable if you have limited experience with Python, or if you just prefer a 
simple one-folder installation.

**Option 2** is preferable if you have some experience working with Python 
environments and installing packages with `pip`, and you prefer to set things up yourself. **Option 2** is also useful if 
you have existing installations of NetMHCpan, GibbsCluster and NetMHCIIpan and you would like to use those.

**Option 1 (the easy way):**

- Briefly, you will have to download NetMHCpan, NetMHCIIpan 
and GibbsCluster from DTU Health Tech. Once that is done you will download MhcVizPipe from the [releases section of 
  this repository](https://github.com/CaronLab/MhcVizPipe/releases) (choose the download which is appropriate for 
  your operating system, i.e. either MacOS or Linux) and extract it to a location of your choosing. This will create a
  directory called "MhcVizPipe". After that, extract
  the NetMHCpan, GibbsCluster and NetMHCIIpan archives into the "tools" directory, located in the "MhcVizPipe" 
  directory. You should now be able to run MhcVizPipe by double clicking the MhcVizPipe executable or running the 
  MhcVizPipe.sh script from the terminal.
- See the **Easy installation** section under **Contents** below.

**Option 2 (the do-it-yourself way):**

- This option is still not too involved, but it does require a little experience working with Python environments and 
  running things from the terminal.
- See **Do-it-yourself installation** below.

## Contents

### Easy installation
1. [Downloading third-party software](https://github.com/CaronLab/MhcVizPipe/wiki/Downloading-third-party-software)
2. [Installing MhcVizPipe](https://github.com/CaronLab/MhcVizPipe/wiki/Easy-install-mhcvizpipe)

### Do-it-yourself installation
1. Installing Python3 (if needed)
    1. [Mac OS installation](https://github.com/CaronLab/MhcVizPipe/wiki/Python3-Installation-Mac)
    2. [Linux installation](https://github.com/CaronLab/MhcVizPipe/wiki/Python3-Installation-Linux)
2. [Downloading third-party software](https://github.com/CaronLab/MhcVizPipe/wiki/Downloading-third-party-software)
3. [Installing third-party software](https://github.com/CaronLab/MhcVizPipe/wiki/Installation-of-third-party-software)
4. [Installing MhcVizPipe](https://github.com/CaronLab/MhcVizPipe/wiki/Installing-MhcVizPipe)
5. [Setting up MhcVizPipe](https://github.com/CaronLab/MhcVizPipe/wiki/Running-and-setting-up-MhcVizPipe)

### Using MhcVizPipe
- [Usage](https://github.com/CaronLab/MhcVizPipe/wiki/Usage)