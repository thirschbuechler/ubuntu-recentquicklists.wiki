Required: python3

#Installation
To get the script and run it manually:
* open a Terminal (or crtl+alt+t)
* `cd ~/`
* `git clone https://github.com/thirschbuechler/ubuntu-recentquicklists.git`
* `cd ubuntu-recentquicklists`
* `sudo chmod a+x ubuntu-recentquicklists.py`
* `python3 "ubuntu-recentquicklists.py"`





#Autorun
For convenience you may add the script to Ubuntu's "Startup Applications" in the unity launcher.

(Note: That creates a `.desktop` file in `~/.config/autostart`. Don't attempt to load it via init.d or crontab ..just causes headaches..)