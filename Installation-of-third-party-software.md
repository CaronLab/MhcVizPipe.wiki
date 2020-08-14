# Installing third-party software

You need to install the following software from DTU Health Tech for MVP to work properly (NOTE: if you will never run both class I and class II MHC samples, then you only need to install the applicable netMHCpan, e.g. netMHCpan for class I, netMHCIIpan for class II):
- NetMHCpan
- NetMHCIIpan
- GibbsCluster

**_If you already have these softwares installed you can skip all this_**

DTU Health Tech has a nice download center: https://services.healthtech.dtu.dk/software.php

To download the software, find it in the list and click on it. Then chose the appropriate version:
- NetMHCpan: choose either 4.0 or 4.1. MVP is compatible with both of them. Right now we are using 4.0.
- NetMHCIIpan: 4.0
- GibbsCluster: 2.0f (GibbsCluster is down near the bottom under **"Bioinformatic Tool Software Downloads"**.

After you click on a link, you are taken to a form to enter your name, email and agree to a license (this is why we can't ship MVP with these tools built in). You will get an email within a few minutes with a download link.

After you download the files, unzip them into a location of your choosing.

The readme files that come with the tools have pretty good installation instructions. Here is an overview:
- For NetMHCpan and NetMHCIIpan you will have to download a separate data file to put in the directory. They explain in the readme how to do this.
- For all of the tools, you need to edit the startup script a little. This will be the file with the same name as the respective piece of software (e.g. gibbscluster). The script actually has decent instructions inside it as to what you need to do, so refer to that as well as the following. I'll explain this for NetMHCpan, but the others are similar.
   - Open it up with a text editor.
   - Find a line that starts with `setenv NMHOME`. After `setenv NMHOME`, delete the remainder of the line and type the full path to the NetMHCpan folder (i.e. the folder that contains the file you are currently editing). Note that if you are doing this for GibbsCluster, the thing to look for is `setenv GIBBS`.
   - For NetMHCpan and NetMHCIIpan, you also need to look for `setenv TMPDIR`. After this you can choose a location where the program keeps its temporary files. If you have no idea, then use this: `setenv TMPDIR $NMHOME/tmp`. That tells it to use a folder called `tmp` inside the NMHOME directory you defined above. Whatever you choose to do, make sure the folder exists, because the programs aren't smart enough to make it if it doesn't.

You now have a choice: copy the files you just edited to somewhere on your PATH, or don't. PATH??? It it a list of special folders and files you can access directly from the command line from anywhere! Usually locations like /usr/bin or /bin are on your path (along with bunches of others). It's super handy, but you really do not want to deal with this you do not need to because we are going to tell MVP where to find the tools.

The readme files for the above software also have instructions on how to test that they are working properly. It involves running the tool on some test data that comes along with it and making sure the results match an example result file. You really should do this just to make sure everything is good.