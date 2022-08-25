Obtain [Boston icon theme package](https://www.pling.com/p/1012402/) on Pling / OpenDesktop platform and unzip it.

* Copy Boston folder in `/YOUR-HOME/.icons` directory (create the folder if it doesn't exist)
* For all users copy it into `/usr/share/icons` *(root mode is needed)*
* Apply changes (with [GNOME Tweaks](https://gitlab.gnome.org/GNOME/gnome-tweaks) or equivalent)

**No GNOME Tweaks app to change icon theme?** Don't worry. Open a terminal and type:

`gsettings set org.gnome.desktop.interface icon-theme 'Boston'`

or 


`gsettings set org.gnome.desktop.interface icon-theme 'Boston-cardboard'` for the alternative color.

