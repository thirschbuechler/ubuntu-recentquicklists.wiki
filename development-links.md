https://wiki.ubuntu.com/Unity/LauncherAPI

http://askubuntu.com/questions/16580/where-are-file-associations-stored

http://stackoverflow.com/questions/24518522/run-python-script-at-startup-in-ubuntu

http://askubuntu.com/questions/157281/how-do-i-add-an-icon-to-the-unity-dock-not-drag-and-drop/157288#157288

how to kill the script: kill all python3 instances in gnome's system monitor;) However, if you simply rerun the script (after i.e. making changes), it usually disconnects the prior script from dbus and takes over (but old one stays in memory for some time if you don't kill it). Also, for dev-purposes better run it via command line, as if you don't you may have added a syntax error, which would prevent the new instance from running.

#Why didn't I use init.d or crontab for autorun?
Cause it sucks. I've had tons of issues trying to connect the script to the current Xserver session, screw that.
If someone ever tries something similar, i can recommend setting up `Xeyes` for autorun-testing (to make sure Python or Gtk issues can be seperated from Xserver issues).