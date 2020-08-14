# Installation of Python

It is quite possible that your Linux or Mac computer already has Python3.7 or or a higher version installed. To check this, open a terminal (I know we said you wouldn't have to do much from the terminal, but you _do_ need to do a _little_ bit. It won't be that bad.)
- On a Linux machine, you should be able to do this with ctr+alt+t (pressing those keys at the same time, of course).
- On a Mac, open up Spotlight Search (or whatever it is called on your Mac, just open the search thingy) and search for "terminal".

Now that you have a terminal open, type this: `python --version` and hit enter. If the result looks something like `Python 3.7.x` or `Python 3.8.x`, where x is any number, you are good to go! If not, then try these commands: `python3 --version` or `python3.7 --version` or `python3.8 --version`. If any of those works, then you are again good to go!

Well, actually, you need to see if you also have PIP installed. Pip? You will need it to install MVP. Check this the same way you did Python, but type `pip` instead of `python`. e.g. `pip --version`. At the end of the line it spits out, you will see a python version in parentheses. You want this to match the python version you found above. If you have to type something like `python3` above, this you will probably need to type `pip3` here, and so on. If you do not seem to have pip installed, please talk to you infomatic friends and ask for help. If you have none, you can raise an issue on our [issues page](https://github.com/kevinkovalchik/MhcVizPipe/issues) and ask us for help!

But what if you found out that you don't have Python3.7+ installed??!?! Well, then you need to install Python3.7 or 3.8.
#### Installing Python3 on a Linux computer
You still have the terminal open, right? Good! Carefully type the following command and hit enter:
```
sudo apt-get update
```
It's going to ask for your password. If you password doesn't seem to be good enough, talk to your bioinformatics friends or IT-type person and ask about it. After you enter your password, it's going to churn for a little while. Was that it? No! Now you need to do this one:
```
sudo apt-get install python3
```
Again, it is going to churn for a while. It will probably ask you to press `y` once or twice.

Now are you done? Almost! We just to make sure everything we need is there. Again, like above, type `python3 --version` and see what it says. It should (hopefully) say something like `Python3.7.8`. The important part is that it is 3.7 or bigger. If so, yay! If not, you'll need to talk to your bioinformaticky friend or ITish friend because this means your Linux distribution doesn't have Python3.7+ in its package list.

Now are we done? There is one final thing to check, which is whether you got Pip with your python installation. Check this as described earlier.

#### Installing Python3.7+ on a Mac computer
Worried after that huge, long guide? Really, it only involved a few lines on the console and hitting enter a few times. Not too bad! But have no fear, things are even easier on a Mac.

Go to the Python3.7.8 download page. Why 3.7.8? Because. Actually, screw that. Click this: https://www.python.org/ftp/python/3.7.8/python-3.7.8-macosx10.9.pkg. Boom! After it downloads, open it up and follow the directions. Bam! You now have Python3.7.8 and Pip installed. No sweat.