Required: python3

#Installation
To get the script and run it manually:
* open a Terminal (or crtl+alt+t)
* `cd ~/`
* `git clone https://github.com/thirschbuechler/ubuntu-recentquicklists.git`
* `cd ubuntu-recentquicklists`
* `python3 "ubuntu-recentquicklists.py" &`
* `exit`



After having cloned from git once, you don't have to do it every time, unless you want to update the script to its newest version. Be aware however, that this will erase any changes you've put in the script yourself.
(It is crucial to call the script via `python3 script.py`, not `python script.py` since it won't work if you don't.)

Make sure to type `exit` instead of closing the shell-window, as the latter would kill the script (more info: http://unix.stackexchange.com/questions/134924/i-am-using-why-isnt-the-process-running-in-the-background)
#Link
You either could put the script (py-file) directly on your desktop or make a link, for execution via doubleclicking and `run in terminal` (runs as long the popped up terminal isn't killed) or `run in background` (as long as you don't logout/restart). For that, rightclick on the py-file and goto permissions - enable executing as program
#Autorun
For convenience you may add the script to Ubuntu's "Startup Applications" in the unity launcher.

(Note: That creates a `.desktop` file in `~/.config/autostart`. Don't attempt to load it via init.d or crontab, that just causes headaches)