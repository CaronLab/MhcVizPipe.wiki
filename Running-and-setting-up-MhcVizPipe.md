# Running MhcVizPipe for the first time

The first time you run MhcVizPipe you will need to set a few things up (unless you did the 
[easy install](https://github.com/kevinkovalchik/MhcVizPipe/wiki/Easy-install-mhcvizpipe),
in which case all this has been done for you!).

#### Starting MhcVizPipe

1. From the terminal type in the following:
    ```
    python -m MhcVizPipe.gui
    ```
   Don't forget to hit enter. Also, don't forget the `-m`, because then it won't work.

    Actually... don't forget any of it! Write it down.

2. A nice little welcome message should pop up.
Somewhere in that message, you will find a web-link. Open it up!
(note, you probably will have to right-click it to open it).

![](images/terminal-at-run-time.png)

3. Now you should be seeing MhcVizPipe for the first time, and it is running on your computer!
    - If you want, you can bookmark the page that is running MVP. It will be the same address every
    time you start the program unless you or someone else changes the server parameters in the settings
    (see below).

#### Changing the default settings

1. Before you try to run anything, you need to configure MVP's settings. To do so, click the "Settings" button in the 
upper-right corner of the screen.

    ![settings](images/click_settings.png)
    
    This will open up a dialog to edit the settings:
    
    ![settings](images/settings_modal.png)

2. The things you need to worry about right now are in the [DIRECTORIES] section. 
    - What you need to do is point each variable toward something that will start the respective software. 
If the tools are in your PATH (e.g. you placed them in a `bin` folder during installation or you used the
easy installation script), you can probably leave the defaults because they will start 
up the respective programs if they are in the PATH. If they aren't, then you
need to point them at the files you edited in the
[installing third-party software section.](https://github.com/kevinkovalchik/MhcVizPipe/wiki/Installation-of-third-party-software)
    - To set the location for each tool, you need to change the text on the right side of the equals signs 
    (i.e. =). For example, on my computer I would set up the variables like this:

        ```
        netmhcpan path = /home/labcaron/Projects/Software/netMHCpan-4.0/netMHCpan
        netmhciipan path = /home/labcaron/Projects/Software/netMHCIIpan-4.0/netMHCIIpan
        gibbscluster path = /home/labcaron/Projects/Software/GibbsCluster-2.0/gibbscluster
        ```
    
    - You also need to specify which version of NetMHCpan is installed and a temp directory where MVP will keep 
    temporary files like GibbsCluster and NetMHCpan output. The default for the temp directory is `/tmp/mhcvizpipe`,
    which is fine to keep if you don't care where they go. On my computer here is what the netMHVpan version and 
    temp directory settings look like:
        ```
      netmhcpan version = 4.0
      temp directory = /tmp/mhcvizpipe
      ```

    **IMPORTANT**
    
    Do not every change the section headers (the things in brackets) or anything to the left of an
    equals sign. If you do, things will not run correctly.
    
    Note that nothing gets applied until you click "Done", so you can always click "Cancel" if you want
    to revert any changes you have made.
    
    If you need to go back to the default settings, you can do so by clicking "Load Defaults". Note that the 
    defaults will not be applied until you click "Done".

#### Other settings
- [ANALYSIS]
Under this somewhat misnomer of a section header you will find settings related to the
creation of sequence motif logos. Generally you won't need to change these unless you prefer
Shannon logos to Kullback-Leibler logos.

- [SERVER]
You shouldn't usually need to change these settings unless you are setting MVP to run over a local
network and you want to change the port, or if you have some conflict with a port on your computer
and you need to change it. Timeout just has to do with how long (in seconds) the server will 
wait when a task is running, e.g. NetMHCpan or GibbsCluster most likely, before raising an error. The
default is one hour in case you run something really big that is difficult for GibbsCluster to
process. Usually this is way more time than you will need.

## Go!

Now you can [analyze samples with MVP!](https://github.com/kevinkovalchik/MhcVizPipe/wiki/Usage)