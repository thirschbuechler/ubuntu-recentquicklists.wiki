In the configuration-file `urq.conf` (same folder as script) you can tweak the following settings (after having run the script at least once):

* **maxage** [integer in days/minutes<sup>[1](#ft1)</sup>]: files which were opened/modified more  days ago than specified, will be left out
* **onlycritical** [True/False]: only log events which prevent script execution _(syntax errors due to changes in pythoncode only get caugth by the terminal, though)_
* **verboselogging** [True/False]: also log minor activites
* **startupsplash** [True/False]: show a notification bubble on script startup
* **shortnagging** [True/False]: If I try opening a renamed/moved/deleted file, keep the notification short
* **showfullpath** [True/False]: shall the quicklists contain the path as well
* **maxentriesperlist** [integer]: how many entries each single quicklist may have (can prevent labyrinth of files / screen clipping)

<a name="ft1">1</a>: since my Upgrade to Ubuntu 16.04 I have the impression it's minutes.. why the hell would the Gtk team change that? dunno.. (30.July.16)

logging-file is named `ubuntu-recentquicklists.out` (also same folder as script)

Please note that broken entries (e.g. `maxage = vanilla`) may prevent the script from running at all, so be careful, and rename/delete the settings file if the script doesn't run. It gets generated automatically with the default values, once deleted.

#Warning!
If you turn logging on, keep in mind:
* it can be taxing on your drive, if you use a SD-card (e.g. Raspberry Pi)
* the logfile doesn't get deleted automatically (size-limited, though)