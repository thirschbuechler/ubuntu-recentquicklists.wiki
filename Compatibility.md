#Working
tough most apps should work who are located in `/usr/share/applications`, but these are explicitly confirmed.
Also, if you'd like them to list (or not list) certain filetypes, change their `MimeType` as described in "Manual adding"
* Nemo (file manager)
* Libre Office (Writer, Calc, Impress)
* Gedit
* VLC
* google-chrome (local html tested)
* Firefox (tough i'd suggest removing its graphic-mimetypes, it's no damn image viewer after all)
* Audacity

Kde4-apps
* Okular (pdf)

Wine-apps (especially via PlayOnLinux, see "manual adding"), like
* Irfanview

Okular:make sure it's `okularApplication_pdf.desktop`, not `okular.desktop` (attach the okular-thinghy to the taskbar which opens when you open a pdf-file, which is not necessarily the same as the one in the unity-launcher)

#Manual adding
* get a `.desktop`-file for your application (i.e. from PlayOnLinux via `makeShortcut`)
* open it via `gedit` or some other text editor
* make sure it has `Exec` and `MimeType` entries
* for `MimeType` you may locate a similar app (e.g. EyeofGnome = "Image Viewer" for irfanview, named `eog.desktop` (in `/usr/share/applications`) and irfanview (usually `i_view32.desktop`)) and copy the `MimeType`-Section
* put it in `/usr/share/applications` and from **there** drag it to the unity launcher (NOT FROM DESKTOP)
* `chmod 644` it
* manually (re)start ubuntu-recentquicklists, or log off and on again if you added it to the autorun-section (or kill all python3 programs)

#Not supported
* gnome-terminal (since it doesn't load files)