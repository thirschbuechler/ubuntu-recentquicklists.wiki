#Working
tough most apps should work who are located in `/usr/share/applications`, but these are explicitly confirmed.
Also, if you'd like them to list (or not list) certain filetypes, change their `MimeType` as described in "Manual adding", as if e.g a txt-file has been added to Libreoffice first, its gedit-entry may point to libreoffice as well. The cheap solution however is to simply put gedit before libreoffice (taskbar vertical: put it to the top, taskbar horizontal: put it left)
* Nemo (file manager)
* Libre Office (Writer, Calc, Impress)
* Gedit
* google-chrome (local html tested)
* Firefox (tough i'd suggest removing its graphic-mimetypes, it's no damn image viewer after all)
* VLC
* Audacity
* Clementine
* Evince (standard pdf viewer)

Kde4-apps
* Okular (pdf)

Wine-apps (especially via PlayOnLinux, see "manual adding"), like
* IrfanView

Okular:make sure it's `okularApplication_pdf.desktop`, not `okular.desktop` (attach the okular-thinghy to the taskbar which opens when you open a pdf-file, which is not necessarily the same as the one in the unity-launcher)


If you don't see anything added to a taskbar-icon, make sure its "locked to launcher", run the `show_logging`-file and restart ubuntu-recentquicklists. Also make sure you've actually recently opened something;)
#Manual adding
* get a `.desktop`-file for your application _(i.e. from PlayOnLinux via `makeShortcut`)_
* put it in `/usr/share/applications` and `chmod 644` it _(to match the other file's permissions)_
* open it via `gedit` or some other text editor
* make sure it has `Exec` and `MimeType` entries
* for `MimeType` you may locate a similar app (e.g. EyeofGnome = "Image Viewer", named `eog.desktop` for IrfanView `i_view32.desktop` and transplant (copy) the `MimeType`-Section (or add whatever mimetypes you like) 
* Now, drag it to the unity launcher (NOT FROM DESKTOP)
* manually (re)start ubuntu-recentquicklists

Note: `/usr/share/applications` is the Unity-Launcher folder, which means: Usually if you open a program through the unity dash, and then "lock it to launcher", it works just fine.

# (re)start
manually (re)start ubuntu-recentquicklists (or kill all python3 programs), or log off and on again if you added it to the autorun-programs 

#Not supported
* (gnome-terminal recent commands (are not files))
* open same file via different programs (see first paragraph of "Working")
* manually removing files or excluding directories (possible workaround: Try this https://github.com/ssokolow/gtk-recent-scrubber, though i haven't)

#My file gets opened by the wrong program
see first paragraph of "Working". You may want to restart ubuntu-recentquicklists after having from i.e. switched from evince to okular, as if an taskbar-icon was added/removed the script has to be rerun (checks for that only on startup).