#Confirmed
though any file-handling apps should work (which have `.desktop` files in `/usr/share/applications` aka the unity dash apps folder), these are explicitly confirmed.
Also, if you'd like them to list (or not list) certain filetypes, change their `MimeType` as described in 
[Manual adding](https://github.com/thirschbuechler/ubuntu-recentquicklists/wiki/Compatibility-&-FAQ/_edit#manual-adding) _(this also change the way Ubuntu suggests apps in the "open with" files dialog)_.

* Libre Office (Writer<sup>[1](#ft1)</sup>, Calc, Impress)
* gedit<sup>[2](#ft2)</sup> (standard plain text editor)
* Google-chrome (local html)
* Firefox<sup>[3](#ft3)</sup>  (local html)
* VLC
* Audacity
* Clementine
* Evince (standard pdf reader)
* Vivaldi browser
* Atom text editor
* Foxit pdf Reader<sup>[4](#ft4)</sup> (linux version)

Kde4-apps
* Okular<sup>[5](#ft5)</sup> (pdf)

Wine-apps (especially via PlayOnLinux, see [Manual adding](https://github.com/thirschbuechler/ubuntu-recentquicklists/wiki/Compatibility-&-FAQ#manual-adding)), like
* IrfanView


<a name="ft1">1</a>: Writer suggestion: remove `text/plain;` from `MimeType=`

<a name="ft2">2</a>: before Ubuntu 16.04, after: mimetype may need to be set manually: add `MimeType=text/plain;`

<a name="ft3">3</a>: though i'd suggest removing its graphic-mimetypes, it's no damn image viewer after all

<a name="ft4">4</a>: go to `~/.local/share/applications`, find "Foxit.desktop" and proceed to [Manual adding](https://github.com/thirschbuechler/ubuntu-recentquicklists/wiki/Compatibility-&-FAQ#manual-adding). Also see [duplicate iconless icon](https://github.com/thirschbuechler/ubuntu-recentquicklists/wiki/Compatibility-&-FAQ#launcher-duplicate-iconless-icon-grey-with-questionmark)

<a name="ft5">5</a>: make sure it's `okularApplication_pdf.desktop`, not `okular.desktop` (attach the okular-thinghy to the taskbar which opens when you open a pdf-file, which is not necessarily the same as the one in the unity-launcher)

#Supported Releases of Ubuntu
Support for this script will only be available for [active LTS releases of Ubuntu](https://wiki.ubuntu.com/Releases).

I'm currently using Ubuntu 16.04 x64 and 14.10 x64, so they are explicitly supported, but anything that runs `Unity` and `python3` should do the trick ;)

#Manual adding
* get a `.desktop`-file for your application _(i.e. from PlayOnLinux via `makeShortcut`)_
* put it in `/usr/share/applications` and `chmod 644` it _(to match the other file's permissions)_
* open it via `gedit` or some other text editor
* make sure it has `Exec` and `MimeType` entries
* for `MimeType` you may locate a similar app (e.g. EyeofGnome = "Image Viewer", named `eog.desktop` for IrfanView `i_view32.desktop` and transplant (copy) the `MimeType`-Section (or add whatever mimetypes you like) 
* Now, drag it to the unity launcher (from this folder, NOT FROM DESKTOP)
* manually (re)start ubuntu-recentquicklists (e.g. start new instance, or logoff/logon again)

Note: `/usr/share/applications` is the Unity-Launcher folder (root permissions for change required), which means: Usually if you open a program through the unity dash, and then "lock it to launcher", it works just fine. Also, if you happen to upgrade Ubuntu instead of making a clean install, the upgrade process creates duplicate entries, unfortunately.

To find out the mimetype of any file, you can upload a (dummy) file of the same type (suffix) [here](http://mime.ritey.com/) (e.g. python --> `text/x-python;`).
# (re)start
manually (re)start ubuntu-recentquicklists (or kill all python3 programs), or log off and on again if you added it to the autorun-programs 

#Not supported
* (gnome-terminal recent commands: are not files)
* manually removing files or excluding directories (possible workaround: Try [this](https://github.com/ssokolow/gtk-recent-scrubber), though be warned I haven't)
* also see: Github issues-tab
* automatically detect a change in launchers: Manually re-run script (e.g. launcher added but no recent files show up)
* rightclick-actions like "lock" or "remove" (Unity doesnt' seem to have a builtin function to do that, see  [Unity API](https://wiki.ubuntu.com/Unity/LauncherAPI) [and askubuntu](http://askubuntu.com/questions/824555/submenu-items-in-unity-launcher-dynamic-quicklist)), but the `[file pinning]`-switch seems to be a sufficient workaround ;)
* recognizing renamed/moved/deleted files right away: see [here](https://bugzilla.gnome.org/show_bug.cgi?id=137278)

This is non-dependent on whether it's the default application or not, what counts here are the mime-types associated with the .desktop-file, see "Manual adding".

#Known Issues
* Nemo (FileManager, Webupd8 repo): loses its own quicklist (home items + bookmarks) when URQ entries appear, which seems to only happen randomly: Set [maxentriesperlist](https://github.com/thirschbuechler/ubuntu-recentquicklists/wiki/Configuration-&-Logging#settings-per-launcher) option for nemo to 0

If you want to report an issue because yours isn't listed in the wiki here or give feedback, you may [open a new issue](https://github.com/thirschbuechler/ubuntu-recentquicklists/issues).


##I've locked a app to the launcher (taskbar) but no recent files appear
steps to try:
* Have a look at [Manual adding](https://github.com/thirschbuechler/ubuntu-recentquicklists/wiki/Compatibility-&-FAQ#manual-adding)
* Log off and on again
* Make sure you have corresponding recent files, ideally open and close something to trigger an update
* Go to your home-folder, ubuntu-recentquicklists, and open the log-file "urq.log"
* Try running the script via terminal

##Sometimes notifications don't show up
..though enabled in the config file (e.g. [startupsplash, shortnagging](https://github.com/thirschbuechler/ubuntu-recentquicklists/wiki/Configuration-&-Logging)).
I've encountered this on having a fullscreen flash video (e.g. youtube html5) open on my second monitor: Notification bubbles may not show up at all, or on another monitor as expected.

##Launcher duplicate iconless icon (grey with questionmark)
see [askubuntu](http://askubuntu.com/questions/465288/launcher-duplicate-iconless-icon)

##Why does my launcher open under a separate icon
see [askubuntu](http://askubuntu.com/questions/648434/why-does-my-custom-launcher-open-under-a-separate-icon)

##How does filepinning work, and why may I need it?
see [here](https://github.com/thirschbuechler/ubuntu-recentquicklists/wiki/File-Pinning)