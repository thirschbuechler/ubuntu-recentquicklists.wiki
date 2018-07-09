Required: python3, git (i.e. `sudo apt-get install git python3 python3-gi`),  Ubuntu Unity, so between about 10.10 and 17.04.
For 17.10 and above: 
[https://github.com/Maestroschan/quicklists-gnome-shell-extension](https://github.com/Maestroschan/quicklists-gnome-shell-extension))




For a more user-friendly installation approach, please visit [Instructables](http://www.instructables.com/id/Ubuntu-Recent-Files-Quicklists-Like-on-Windows-in-/) or [Webupd8](http://www.webupd8.org/2016/08/add-recently-accessed-files-as.html).

#Installation procedure
* open a Terminal (crtl+alt+t)
* `git clone https://github.com/thirschbuechler/ubuntu-recentquicklists.git` (to clone the master branch, the current release can be downloaded [here](https://github.com/thirschbuechler/ubuntu-recentquicklists/releases))
* `cd ubuntu-recentquicklists-Vx.x` (depends on release version)
* `sudo chmod a+x ubuntu-recentquicklists.py`
* `sudo chmod a+x install.sh`
* `sudo chmod a+x update.sh`
* `sudo chmod a+x uninstall.sh`


Now, you have the following options:


* Installation: `./install.sh`
* Update: `./update.sh` (pulls the config file)
* Uninstall: `./uninstall.sh`
* Running it without installation`./ubuntu-recentquicklists.py` (or simply double-click)

install.sh puts the folder into your home-directory and makes it autorun at startup.

#Autorun
For convenience, `install.sh` adds the script to Ubuntu's "Startup Applications", which could also be done manually via running `gnome-session-properties` and adding it there via `add`, `browse`.

(Note: That creates a `.desktop` file in `~/.config/autostart`. Don't attempt to load it via init.d or crontab, that just causes headaches)

#Update
To update to the current version, you can simply perform the installation procedure all over again. However, if you care to keep it clean, please delete the old installation first (you can keep `urq.conf` though, if you want to. `update.sh` pulls your config-file, then instructs to uninstall and install afterwards).