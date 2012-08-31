PutWindow
=========

An gnome-shell extension that makes window movement a lot easier. It can be compared with a basic version of the compiz grid plugin.

[README](https://github.com/negesti/gnome-shell-extensions-negesti/blob/master/README.md)

Fastrizwaan has created a [video!](http://www.youtube.com/watch?v=2XTdRSXoTMc)  THANKS!


*  [Auto Resize](https://github.com/negesti/gnome-shell-extensions-negesti/wiki/Auto-Resize)


Install
-------
The extension does not require any addional libraries. 

### gnome.extensions.org

Install the extension from [Gnome Extensions](https://extensions.gnome.org/extension/39/put-windows/)

### Manual

1. Checkout the sources
1. copy the files to ~/.local/share/gnome-shell/extensions/putWindow@clemens.lab21.org
1. enable the extension with the gnome-tweak-tool 

**Keyboard bindings**
------------------------------

Gnome Shell 3.4
---------------

Open https://extensions.gnome.org/local in your browser and open the preferences. (Keybindings
are collapsed by default)

If you want to use NUM-Pad 1-9 for moving around your windows make sure, the Numpad is enabled e.g. use the numbers instead of names (HOME, INSERT,...) i had some problems with the Named buttons.


**Default Bindings**

After installing the extensions default bindings are loaded from the schema file: 
 
 * **put-to-center**      _<Super>KP_5_
 * **put-to-location**    _<Super>KP_0_
 * **put-to-corner-ne**   _<Super>KP_9_
 * **put-to-corner-nw**   _<Super>KP_7_
 * **put-to-corner-se** _<Super>KP_3_
 * **put-to-corner-sw** _<Super>KP_1_
 * **put-to-side-n** _<Super>KP_8_
 * **put-to-side-s** _<Super>KP_2_
 * **put-to-side-e** _<Super>KP_6_
 * **put-to-side-w** _<Super>KP_4_

Gnome Shell 3.2
---------------

The keybindings must be configured using gsettings. This can be done using gsettings command line tool or using dconf-editor.
 
#### Gsettings-Schema

    org.gnome.desktop.wm.keybindings

#### Keys

    move-to-workspace-1         // used for move to "configure location"
    move-to-center              // press twice to maximize the window
    move-to-corner-ne, move-to-corner-se, move-to-corner-sw, move-to-corner-nw
    move-to-side-n, move-to-side-e, move-to-side-s, move-to-side-w

The extension uses predefined keybindings, which may already be configure on your system. You can check this with dconf-editor or with

    gsettings get org.gnome.desktop.wm.keybindings move-to-side-n

If you want to use NUM-Pad 1-9 for moving around your windows don't forget the "_" e.g.KP_1, KP_2, ... and use the numbers instead of names (HOME, INSERT,...) i had some problems with the Named buttons.
Getting the Keycode

If you are not sure, whats the name of the key you want to use, find it out with xev:

    // Sample Return for Numpad 1 (KP_1)
    KeyPress event, serial 32, synthetic NO, window 0x2800001,
       root 0x15d, subw 0x0, time 17466020, (139,112), root:(141,168),
       state 0x10, keycode 87 (keysym 0xffb1, **KP_1**), same_screen YES,

#### gsettings

Use this commands to set the bindings to super + numpad numbers:

    gsettings set org.gnome.desktop.wm.keybindings move-to-workspace-1 "['<Alt>KP_0']"
    gsettings set org.gnome.desktop.wm.keybindings move-to-center "['<Alt>KP_5']"
    gsettings set org.gnome.desktop.wm.keybindings move-to-corner-ne "['<Alt>KP_9']"
    gsettings set org.gnome.desktop.wm.keybindings move-to-corner-nw "['<Alt>KP_7']"
    gsettings set org.gnome.desktop.wm.keybindings move-to-corner-se "['<Alt>KP_3']"
    gsettings set org.gnome.desktop.wm.keybindings move-to-corner-sw "['<Alt>KP_1']"
    gsettings set org.gnome.desktop.wm.keybindings move-to-side-n "['<Alt>KP_8']"
    gsettings set org.gnome.desktop.wm.keybindings move-to-side-s "['<Alt>KP_2']"
    gsettings set org.gnome.desktop.wm.keybindings move-to-side-e "['<Alt>KP_6']"
    gsettings set org.gnome.desktop.wm.keybindings move-to-side-w "['<Alt>KP_4']"

#### Using dconf-editor

dconf-editor is not included in the Ubuntu default installation.

    apt-get install dconf-tools

Start dconf-editor and navigate to org.gnome.desktop.wm.keybindings. Now you should see the keybinding for:

    move-to-workspace-1         // used for move to "configure location"
    move-to-center              // press twice to maximize the window
    move-to-corner-ne, move-to-corner-se, move-to-corner-sw, move-to-corner-nw
    move-to-side-n, move-to-side-e, move-to-side-s, move-to-side-w
