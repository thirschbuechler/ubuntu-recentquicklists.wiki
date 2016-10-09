#Configuration
In the configuration-file `urq.conf` (same folder as script) you can tweak the following settings (after the script has run at least once and generated the file).


Please note that broken entries (e.g. `maxage = vanilla`) may prevent the script from running at all, so be careful, and rename/delete the settings file if the script doesn't run. It gets generated with the default values automatically if deleted.

##General Settings
* **maxage** [integer, in days]: files which were opened/modified more  days ago than specified, will be left out
* **onlycritical** [True/False]: only log events which prevent script execution _(syntax errors due to changes in pythoncode only get caugth by the terminal, though)_
* **verboselogging** [True/False]: also log minor activites
* **startupsplash** [True/False]: show a notification bubble on script startup
* **shortnagging** [True/False]: when opening a renamed/moved/deleted file, keep the notification short
* **showfullpath** [True/False]: shall the quicklists contain the path as well
* **maxentriesperlist** [integer]: how many entries each list may have (can prevent labyrinth of files / screen clipping)
* **resolvesymlinks** [True/False]: makes quicklists read "The_file" instead of "The_Link_to_the_file"

##Settings per Launcher
* **maxentriesperlist** [integer]: defaults to the general setting if unset
* **pinnedfiles** [string]: Semicolon-seperated string of files to pin permanently, gets auto-generated via [pinning files the GUI-way](https://github.com/thirschbuechler/ubuntu-recentquicklists/wiki/File-Pinning) but can be edited manually (cfg file only gets read at startup though, so restart the script or log off and on again to see changes if you installed it. Pinning files after having edited this string manually may overwrite it)

#Logging
The logging-file is named `urq.out` (in same folder as script), logging options are described above.

##Warning!
If you turn on `verboselogging`, keep in mind:
* it can be taxing on your drive, if you use a SD-card (e.g. Raspberry Pi)
* logfile(s) don't get deleted automatically (size-limited though, have a look at `log3.py`)