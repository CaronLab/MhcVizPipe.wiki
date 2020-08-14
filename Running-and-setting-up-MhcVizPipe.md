# Running MhcVizPipe for the first time

From the terminal (okay, okay... so you do need to use the terminal every time you want to run it, but it's super simple) type in the following:
```
python -m MhcVizPipe.gui
```
Don't forget to hit enter. Also, don't forget the `-m`, because then it won't work.

Actually... don't forget any of it. Write it down if you need to.

A nice little welcome message should pop up followed by some server-ish looking gibberish.
Somewhere in that message and following it, you will find a web-link. Open it up!
(note, you probably will have to right-click it to open it).

Now you should be seeing MhcVizPipe for the first time, and it is running on your computer!

If you want, you can bookmark the page that is running MVP. It will be the same address every
time you start the program unless you or someone else changes the server parameters in the settings
(see below).

#### Changing the default settings

Before you try to run anything, you need to configure MVP's settings. To do so, click the "Settings" button in the upper-right corner of the screen.

![settings](images/click_settings.png)

This will open up a dialog to edit the settings:
![settings](images/settings_modal.png)

The things you need to worry about right now are in the [DIRECTORIES] section. What you need
to do is point each variable toward something that will start the respective software. 
If the tools are in your PATH, you can probably leave the defaults because they will start 
up the respective programs if they are in the PATH. If they aren't, then you
need to point them at the files you edited in the
[installing third-party software section.](https://github.com/kevinkovalchik/MhcVizPipe/wiki/Installation-of-third-party-software) What this means, is 
you need to change the text on the right side of the equals signs (i.e. =). For example, on my
computer I would set up the NetMHCpan variable like this:

```
NetMHCpan path = /home/labcaron/Projects/Software/netMHCpan-4.0/netMHCpan
```

The `temp directory` parameter is where MVP keeps its temporary files like GibbsCluster and NetMHCpan
output. The default is /tmp, which works fine on Linux systems if you don't want to worry about it.
On a Mac you should probably change this to something else. Possible `/var/TMP` if you want to set it 
and forget it. If you want to access these files you should put it somewhere in you home directory.

**IMPORTANT**

Do not every change the section headers (the things in brackets) or anything to the left of an
equals sign. If you do, things will not run correctly.

If for some reason the settings get messed up, you can go back to the defaults by clicking 
"Load Defaults". Note that the changes will not be applied until you click "Done", so if you
accidentally click the defaults button after you set everything up,
you can always click "Cancel" and everything will be okay.

## Go!

Now you can [run MVP!](https://github.com/kevinkovalchik/MhcVizPipe/wiki/Usage)