# Easy installation of MhcVizPipe

This will guide you on how to use our setup utility to install MhcVizPipe and all its requirements, including Python,
NetMHCpan, NetMHCIIpan, and GibbsCluster. Below you will find both a quick version (for those comfortable using
the terminal) and a step-by-step version (for those who are not as familiar with the terminal) of the instructions for
running the installer.

To use the installer, you must have downloaded NetMHCpan, NetMHCIIpan and GibbsCluster. You don't need to install
them as the installer takes of that for you. If you have not yet downloaded these files, go to the
[the previous section](https://github.com/CaronLab/MhcVizPipe/wiki/Downloading-third-party-software).

#### Quick version of instructions

Here is the **quick version** of the installation steps:
1. Right-click and choose "save link as" to download [this installation script](https://github.com/CaronLab/MhcVizPipe/raw/master/MhcVizPipe_install.sh) and place
it in the same directory as your download files from [the previous section](https://github.com/CaronLab/MhcVizPipe/wiki/Downloading-third-party-software).
2. Open a terminal and navigate to this directory
    - Example: Invoke the following command (i.e. type it and hit enter): `cd \Users\isoiris\Downloads\MVP_Tools`,
    where you would replace `\Users\isoiris\Downloads\MVP_Tools` with the path to the directory on your computer.
3. (Mac OS users only) Invoke this command: `xattr -dr com.apple.quarantine MhcVizPipe_install.sh`
    - In case the system flags the file as coming from an unverified developer
4. Invoke this command: `chmod +x ./MhcVizPipe_install.sh`
    - To allow the file to be executed from the command line
5. Invoke this command: `./MhcVizPipe_install.sh`

And that's it!

#### Step-by-step version of instructions

For those who are not as familiar with using the terminal, here is a **step-by step version**. It will help to 
read through all the steps before you start so you know what to expect and don't miss anything.

1. Download [this file](https://github.com/CaronLab/MhcVizPipe/raw/master/MhcVizPipe_install.sh) (you probably need
to right-click and choose "save link as") and place
it in the same directory as your download files from [the previous section](https://github.com/CaronLab/MhcVizPipe/wiki/Downloading-third-party-software).

    The directory should now look like this:
    - gibbscluster-2.0.Linux.tar.gz **_or_** gibbscluster-2.0.Darwin.tar
    - netMHCIIpan-4.0.Linux.tar.gz **_or_** netMHCIIpan-4.0.Darwin.tar
    - netMHCpan-4.1.Linux.tar.gz **_or_** netMHCpan-4.1.Darwin.tar (or the same for version 4.0)
    - MhcVizPipe_install.sh
    
2. Open a terminal in this directory. If you aren't sure how to do this, here is one handy way to do it that works
on most Linux and Mac systems:
    1. In your open file browser, go up one directory level. e.g. If you are in a folder with the path
    ~/Home/Documents/mhc_tools, you should go to ~/Home/Documents.
    2. Open a new terminal window
        - In Linux, use the ctrl+alt+t shortcut
        - On a Mac, use Spotlight to search for terminal and then open it
    3. In the terminal type `cd ` plus a space after it. Do not hit enter.
        - Note that there is a space after "cd".
        - The terminal will look something like this:
        
            ```
            cd 
            ```
            
    4. In your file browser, find the folder that have all your downloads and the install script in it.
    5. Drag the folder into the terminal, just as if you were dragging it into another folder.
        - The path to the folder will appear in the terminal after the "cd ". It should now look something
        like this (with the path replaced by the path on your own computer):
        
            ```
            cd '~/Home/Documents/mhc_tools'
            ```
    6. Hit enter!
        - Now that folder is open inside your terminal
3. Now you need to enter two or three commands into the terminal:
    1. FOR MAC USERS ONLY: Type or copy-paste the following command: xattr -dr com.apple.quarantine MhcVizPipe_install.sh
        1. Now the terminal should look something like:
        
            ```
           xattr -dr com.apple.quarantine MhcVizPipe_install.sh
            ```
        2. Hit enter
            - Often in Mac OS a downloaded file will be flagged as coming from an unverified developer and the
            system will not let it run. This avoids that problem.
    2. Type or copy-paste the following command: chmod +x ./MhcVizPipe_install.sh
        1. Now the terminal should look something like:
        
            ```
            chmod +x ./MhcVizPipe_install.sh
            ```
        2. Hit enter
            - Nothing will seem to happen, but what this does is allow you to execute the file from the command line.
    3. Type or copy-paste the following command: ./MhcVizPipe_install.sh
        1. Now the terminal should look like:
        
            ```
            ./MhcVizPipe_install.sh
           ```
            
        2. Hit enter
            - The install script should now start!

#### After the installer starts

The installer will ask you some questions about how to set up your installation:
- Where do you want to place the MhcVizPipe installation folder?
    - The default is fine unless you have a special way of organizing your software tools.
- Do you want to place MhcVizPipe in your PATH?
    - The answer to this should be yes.
    - Placing it in your path means that all you need to do to start MVP is open up a terminal and type
    `MhcVizPipe` and hit enter. You don't need to be in a special location or remember a complicated command.
- Do you want to place NetMHCpan, NetMHCIIpan and GibbsCluster in your PATH?
    - If you do this you will be able to use these tools from any terminal using these commands:
    
        `netMHCpan`, `netMHCIIpan` or `gibbscluster`
    - Do this if you plan on using these tools independent of MhcVizPipe.
    - Explaining how to use these tools is beyond the scope of this documentation. If you need help with them,
    just entering the tool command as above will bring up the tool documentation.
    
Once the installation is finished you should be able to start MhcVizPipe!

#### Starting MhcVizPipe

1. From the terminal type in the following:
    ```
    MhcVizPipe
    ```
   and hit enter!

2. A nice little welcome message should pop up.
Somewhere in that message, you will find a web-link. Open it up!
(note, you probably will have to right-click it to open it).

    ![](images/terminal-at-run-time.png)

3. Now you should be seeing MhcVizPipe for the first time, and it is running on your computer!
    - If you want, you can bookmark the page that is running MVP. It will be the same address every
    time you start the program unless you or someone else changes the server parameters in the settings
    (see below).
    
You can now continue to learn how to [use MhcVizPipe](https://github.com/CaronLab/MhcVizPipe/wiki/Usage).