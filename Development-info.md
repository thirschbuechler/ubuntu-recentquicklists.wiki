#Feature list for upcoming release
See [projects-tab](https://github.com/thirschbuechler/ubuntu-recentquicklists/projects)

#How to kill the script
kill all python3 instances in gnome's system monitor;) However, if you simply rerun the script (after i.e. making changes), it usually disconnects the prior script from dbus and takes over (but old one stays in memory for some time if you don't kill it). Also, for dev-purposes better run it via command line, as if you don't you may have added a syntax error, which would prevent the new instance from running.

#Why didn't I use init.d or crontab for autorun?
Cause it sucks. I've had tons of issues trying to connect the script to the current Xserver session, screw that.
If someone ever tries something similar, i can recommend setting up `Xeyes` for autorun-testing (to make sure Python or Gtk issues can be seperated from Xserver issues).

#Manually removing files or excluding directories
* possible workaround: Try this https://github.com/ssokolow/gtk-recent-scrubber, though i haven't)
* find out how to use this "private-flag" has to be applied to files (or what it is or if it even exists), to implement a check in the script would be trivial (https://people.gnome.org/~gcampagna/docs/Gtk-3.0/Gtk.RecentInfo.get_private_hint.html, i haven't really bothered for more than 10min googling, since i don't need that feature)

#Links
https://wiki.ubuntu.com/Unity/LauncherAPI

http://askubuntu.com/questions/16580/where-are-file-associations-stored

http://stackoverflow.com/questions/24518522/run-python-script-at-startup-in-ubuntu

http://askubuntu.com/questions/157281/how-do-i-add-an-icon-to-the-unity-dock-not-drag-and-drop/157288#157288

#How to make an appindicator-icon 
Looked into it, but scrapped the idea for now

http://candidtim.github.io/appindicator/2014/09/13/ubuntu-appindicator-step-by-step.html

https://gist.github.com/candidtim/5663cc76aa329b2ddfb5

and where you may get icons

https://github.com/driftyco/ionicons/tree/master/png/512

#Contribute!
Maybe the functionality gets expanded, maybe someone makes a better version in another programming language, who knows. However, if someone wants to share his/her contribution I'd be happy to confirm the merger into the current dev branch once i've tried it out. I even appriciate half-way solutions, as it may always help someone else to finish the job at some point. You can always keep your code in the drawer, but what the heck, put it on github already so other people may use it as well;)