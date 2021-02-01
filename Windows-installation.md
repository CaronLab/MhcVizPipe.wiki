# Installing MhcVizPipe in Windows

**NOTE: The installation isntructions below won't work for the new packaging of MhcVizPipe. We expect the new
version will still work using the Windows Subsystem for Linux, but we have not had a chance to do any testing yet.**

It is possible to install and run MhcVizPipe on a Windows 10 computer, but it requires a few extra steps.

This installation procedure was tested on a Windows 10 computer with WSL1 (WSL is the Windows Subsystem for Linux). 
If you are already using WSL and aren't sure if you are using WSL1 or WSL2, the following link
has some useful information on this, as well as how to use a specific version of WSL:
https://docs.microsoft.com/en-us/windows/wsl/install-win10

If you have not used WSL before, it is most likely that it is not yet set up on your computer. The following 
instructions will help you install WSL1.

##### Acquire Third-Party Software
1. Download the files for NetMHCpan, NetMHCIIpan and GibbsCluster by following the instructions in in the 
[third-party software section](https://github.com/CaronLab/MhcVizPipe/wiki/Downloading-third-party-software).
2. Create a new folder somewhere convenient (e.g. in your Downloads or Documents folder) and place the downloaded
files in it.

##### Download the Installation Script
1. Right-click and choose "save link as" to download
[the installation script](https://github.com/CaronLab/MhcVizPipe/raw/master/MhcVizPipe_install.sh) and place it in the
folder you created in step 2.

##### Enable Windows Subsystem for Linux
1. Open `Turn Windows features on or off`
    1. either by directly searching for it in the start menu
    2. or going clicking in the start menu on 
        1. Open Settings
        2. Click on Apps
        3. Under Related settings section, click on Programs and Features
        4. On the left pane click Turn Windows features on or off
2. Check the Windows Subsystem for Linux option
3. Click OK
4. Click Restart now

##### Installing Linux distros using Microsoft Store
1. Open Microsoft Store app
2. Search for Ubuntu
3. Click the Get(or Install) button
4. Click the Launch button
5. Create a username for Ubuntu and press Enter
6. Specify a password for Ubuntu and press Enter
7. Confirm the password by entering it again and press enter

##### Installing MhcVizPipe
1. Open the Ubuntu app either from the Microsoft Store or from the start menu
2. Within the Ubuntu console navigate to the folder containing the MhcVizPipe_install.sh file along with the third-party
tools by invoking the following command:
    ```
    cd /mnt/XXX
    ```
    where XXX stands for the Windows file path starting with the disk and finishing with the folder containing the
    installation script.
    
    **IMPORTANT!!** The XXX path needs to be formatted so it only contains forward slashes and you remove the colon after
    the drive letter. For example, if this is the Windows path to your folder
    ```
   C:\Users\Me\Downloads\mvp_files
   ```
   then you would format the cd command like this:
   ```
   cd /mnt/c/Users/Me/Downloads/mvp_files
   ```

3. Invoke `chmod +x ./MhcVizPipe_install.sh`
4. Invoke `./MhcVizPipe_install.sh`
5. Answer y to all prompted questions
6. Wait for automated installation to finish

##### UsingMhcVizPipe
1. Open the Ubuntu app either from the Microsoft Store or from the start menu
2. Invoke `MhcVizPipe`
3. Open a web browser of your choice (e.g. Firefox, Chrome, Microsoft Edge, etc.) and navigate to
http://localhost:8080/

##### Accessing the temp folder of MhcVizPipe
1. Open the Windows File Explorer
2. In the path type `\\wsl$\Ubuntu\tmp\mhcvizpipe`
3. Press Enter

<!---
### Note on WSL 2

If you have WSL 2, it is possible you will need to modify the installation procedure some. WSL 2 does not handle 
cross-system file access as well as WSL 1, so it is possible you will need to move the downloaded installation files
and installation script into the Linux filesystem before running the installer. First install Ubuntu following
the above instructions. Then use these instructions to place all the installation files inside the Linux filesystem.

1. Open the Windows File Explorer
2. In the path type `\\wsl$\Ubuntu\home`
3. Press Enter
    1. You should see a folder with the user name you chose when installing the Ubuntu system
4. Open the folder with your username
5. Make a new folder called "mvp_files" and open it
6. Copy the files for NetMHCpan, NetMHCIIpan and GibbsCluster into this folder
7. Copy or download the installation script into this folder as in the above instructions
8. Proceed with the **Installing MhcVizPipe** section, noting the following change:
    1. In **step 2**, use the following command to navigate to the correct folder:
        ```
       cd ~/mvp_tools
       ```
-->