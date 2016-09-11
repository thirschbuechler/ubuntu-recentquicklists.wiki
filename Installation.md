Required: python3, git, Ubuntu (incl. Unity, so at least Ubuntu 10.10 or something)

(i.e. `sudo apt-get install git python3`)

For a more user-friendly installation approach, please visit [Instructables](http://www.instructables.com/id/Ubuntu-Recent-Files-Quicklists-Like-on-Windows-in-/) or [Webupd8](http://www.webupd8.org/2016/08/add-recently-accessed-files-as.html).

#Installation
To get the script and run it manually:
* open a Terminal (crtl+alt+t)
* `cd ~/`
* `git clone https://github.com/thirschbuechler/ubuntu-recentquicklists.git`
* `cd ubuntu-recentquicklists`
* `sudo chmod a+x ubuntu-recentquicklists.py`
* `sudo chmod a+x log.py`
* `python3 "ubuntu-recentquicklists.py"` (or simply run the script via double-click)



#Autorun
For convenience you may add the script to Ubuntu's "Startup Applications": run `gnome-session-properties` and add it there via `add`, then click`browse` and goto home - ubuntu-recentquicklists - ubuntu-recentquicklists.py. Then add `urq` as name, and a description to remember why you've put it there, done.

(Note: That creates a `.desktop` file in `~/.config/autostart`. Don't attempt to load it via init.d or crontab, that just causes headaches)

#Update
To update to the current version, you can simply perform the installation procedure all over again. However, if you care to keep it clean, please delete the old installation first(you can keep `urq.conf` though, if you want to).