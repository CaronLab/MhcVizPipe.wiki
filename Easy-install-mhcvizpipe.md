# Easy installation of MhcVizPipe

This will guide you on how to install the standalone distribution of MhcVizPipe.

You must first download NetMHCpan, NetMHCIIpan and GibbsCluster. If you have not yet downloaded these files, go to the
[third-party downloads section](https://github.com/CaronLab/MhcVizPipe/wiki/Downloading-third-party-software).

- **Note:** You don't need to do a full installation of 
NetMHCpan, NetMHCIIpan or GibbsCluster for MhcVizPipe to work. All you need to do is extract them to the correct 
  location as described below. However, it would be a good idea to install them at some 
point because MhcVizPipe does not show the full output of the tools, and you will want to run the tools yourself for 
experiments such as mining peptide lists for novel motifs. If you need help doing so, you can follow our 
[installation instructions for the tools](https://github.com/CaronLab/MhcVizPipe/wiki/Installation-of-third-party-software.md). 


## Installation of MhcVizPipe

1. Download MhcVizPipe from the [releases section of this repository](https://github.com/CaronLab/MhcVizPipe/releases) 
   Choose the download which is appropriate for your operating system, i.e. either MacOS or Linux. (if you 
   don't see the downloads section, click on **Assets** under the release) <br><br>
        ![](images/release_assets.png) <br><br>
2. Extract the archive to a location of your choosing. This should create a folder called `MhcVizpipe`
3. Inside the `MhcVizPipe` folder, you should find a folder called `tools` in which there will be a few files. <br><br>
    ![](.Easy-install-mhcvizpipe_images/mvp_folder_contents.png)   <br><br>
   1. Into this `tools` folder copy the archives for NetMHCpan, NetMHCIIpan and GibbsCluster:<br><br>
    ![](.Easy-install-mhcvizpipe_images/tool_folder_contents.png)<br><br>
4. Now try running MhcVizPipe by double-clicking the `MhcVizPipe` executable file in the `MhcVizPipe` folder:<br><br>
    ![](.Easy-install-mhcvizpipe_images/mvp_executable.png)<br><br>
    - **If you are using a Mac and are unable to open the program by double-clicking because Apple does not recognize 
    it, try right-clicking the file and chosing "open" from the menu. You should then have the option to choose to 
      run the file even though it is unsigned by Apple.**
    1. A terminal window should appear and the executable will start to download some required data files for 
    NetMHCpan and NetMHCIIpan: <br><br>
       
       ![](images/downloading-data-files.png) <br><br>
    2. If there are any issues with the download, an error message will appear that will tell you
    how to download the files yourself and where to put them.
    2. Once the downloads are complete, a welcome message should appear. You will find a URL link in the message. To 
       start the MhcVizPipe GUI, right-click the link or copy-paste it into your web browser. <br><br>
       
        ![](images/terminal-at-run-time.png) <br><br>

5. Now you should be seeing MhcVizPipe for the first time: <br><br>
    ![](.Easy-install-mhcvizpipe_images/GUI_starts.png) <br><br>
    - If you want, you can bookmark the page that is running MVP. It will be the same address every
    time you start the program unless you or someone else changes the server parameters in the settings.
    
**You can now continue to learn how to [use MhcVizPipe](https://github.com/CaronLab/MhcVizPipe/wiki/Usage).**