# Installing MhcVizPipe in Windows

It is possible to install and run MhcVizPipe on a Windows 10 computer, but it requires a few extra steps.

If you have not used Windows Subsystem for Linux (WSL) before, it is most likely that it is not yet set up on your 
computer. The following instructions will help you install WSL.

## Enable Windows Subsystem for Linux and install Ubuntu

1. In the Windows search box (in the lower-left corner of the screen, next to the Start menu) type 
`turn windows feature on or off`:  
![](.Windows-installation_images/windows_search_box.png)


2. Click on `Turn Windows features on or off` in the search results:  
![](.Windows-installation_images/search_results.png)


3. In the window which opens, find the entry for `Windows Subsystem for Linux`:  
![](.Windows-installation_images/windows_features_WSL.png)


4. Click the checkbox next to `Windows Subsystem for Linux` (if it is already checked, leave it so):  
![](.Windows-installation_images/checked_WSL.png)


5. Click the `Ok` button at the bottom of the window. The Windows Subsystem for Linux is now enabled on
your computer. We will next install Ubuntu.


6. In the Windows search box, type `microsoft store`:  
![](.Windows-installation_images/microsoft_store_search.png)


7. Click on `Microsoft Store` in the search results:  
![](.Windows-installation_images/microsoft_store_click.png)


8. In the upper-right corner of the Microsoft Store window, click the search icon:  
![](.Windows-installation_images/store_search_icon.png)


9. In the search box, type `ubuntu` and click on `Ubuntu 20.04 LTS`:  
![](.Windows-installation_images/ubuntu_search.png)


10. Once the new page loads, click the `Get` button:  
![](.Windows-installation_images/ubuntu_get.png)


11. The installation should start automatically (note that if it doesn not, an `Install` button should
appear at the top of the page which you can click):  
![](.Windows-installation_images/ubuntu_installing.png)


12. You should see a notification once the installation is complete. To finish the installation of Ubuntu, 
click the `Launch` button:  
![](.Windows-installation_images/launch_ubuntu.png)


13. A window will pop up which looks similar to the Command Prompt or PowerShell. After a minute or two it
will prompt you to enter a username and password. Enter a username and password. You will also be prompted 
to confirm the password. Note that this is for the Ubuntu system, so it does not need to match
your Windows username and password.  
![](.Windows-installation_images/ubuntu_username_password_prompt.png)


14. Ubuntu is now installed on your Windows computer and running through the Windows Subsystem for Linux:  
![](.Windows-installation_images/ubuntu_finished.png)  


15. You can close this window now, as we won't be needing it to run MhcVizPipe. If you are familiar with Linux
and want to be able to run Linux commands and programs on your system, you can always get back here by
searching for `Ubuntu` in the Start menu.
   
## Download MhcVizPipe
1. Download the latest Windows version of MhcVizPipe from https://github.com/CaronLab/MhcVizPipe/releases/latest (if you 
   don't see the downloads section, click on **Assets** under the release)
   ![](images/release_assets.png)
   1. Be sure to choose the file with "Windows" in the name. The file extension should be `.zip`.
2. Extract the file to a convenient location (e.g. in your Documents folder, C:, or anywhere you will remember). 
This will create a new folder called `MhcVizPipe`
   
## Download NetMHCpan, NetMHCIIpan and GibbsCluster
1. Download the files for NetMHCpan, NetMHCIIpan and GibbsCluster by following the instructions in the 
[third-party software section](https://github.com/CaronLab/MhcVizPipe/wiki/Downloading-third-party-software). 
**_When you download the tools, be sure to choose the "Linux" versions_**. There will not be Windows versions.
2. Open the `MhcVizPipe` folder created above in **Download MhcVizPipe**. In it you will find a folder called `tools`.
3. Place the downloaded NetMHCpan, NetMHCIIpan and GibbsCluster files into this `tools` folder. You do not need to 
extract the files.

## Running MhcVizPipe
1. Double-click `MhcVizPipe.exe`, which is found in the MhcVizPipe folder.
2. If all goes well, the following will happen:
   1. The files you downloaded from DTU Health Tech will be extracted, creating three new folders in the `tools` 
directory.
   2. Some data files required by NetMHCpan and NetMHCIIpan will be automatically downloaded. Note that this can sometimes
take a while depending on the quality of the connection to DTU Health Tech.
   3. Because of some possible Windows issues with Linux links (similar to Windows shortcuts) in the NetMHCpan and 
   NetMHCIIpan directory structure, some links to the data files will be replaced with hard copies of the files. This
   can take a while, but it will only need to be done the first time to run the program.
   4. You will see a welcome screen for MhcVizPipe. The message will prompt you to open http://localhost:8080/ in your 
web browser. You can copy and paste it into your browser, or you might be able to right-click or ctrl+click the link 
and choose to open it. This will open the graphical user interface for MhcVizPipe:  
   ![](.Windows-installation_images/mhcvizpipe-win-welcome.png)