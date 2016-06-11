Required: python3, git, Ubuntu (incl. Unity, so at least Ubuntu 10.10 or something)

(i.e. `sudo apt-get install git python3`, to get Unity you may have to upgrade Ubuntu itself)

#Installation
To get the script and run it manually:
* open a Terminal (crtl+alt+t)
* `cd ~/`
* `git clone https://github.com/thirschbuechler/ubuntu-recentquicklists.git`
* `cd ubuntu-recentquicklists`
* `sudo chmod a+x ubuntu-recentquicklists.py`
* `sudo chmod a+x log.py`
* `gedit log.py` and change the username from 'test' to your username (leave quotes, mind upper/lower case)
* `python3 "ubuntu-recentquicklists.py"`, or simply run it via doubleclicking





#Autorun
For convenience you may add the script to Ubuntu's "Startup Applications" (GUI program in the Unity launcher).

(Note: That creates a `.desktop` file in `~/.config/autostart`. Don't attempt to load it via init.d or crontab ..just causes headaches..)