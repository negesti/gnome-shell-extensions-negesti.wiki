PutWindow
=========

An gnome-shell extension that makes window movement a lot easier. It can be compared with a basic version of the compiz grid plugin.

[README](https://github.com/negesti/gnome-shell-extensions-negesti/blob/master/README.md)

Fastrizwaan has created a [video!](http://www.youtube.com/watch?v=2XTdRSXoTMc)  THANKS!


*  [Auto Resize](https://github.com/negesti/gnome-shell-extensions-negesti/wiki/Auto-Resize)


Install
-------
The extension does not require any additional libraries. 

### gnome.extensions.org (Recommended)

Install the extension from [Gnome Extensions](https://extensions.gnome.org/extension/39/put-windows/)

### Manual 

1. Checkout the sources
1. copy the putWindow@clemens.lab21.org folder to ~/.local/share/gnome-shell/extensions/
1. restart the shell
 1. Using "run command": Alt + F2, r
 1. In a terminal: `gnome-shell --replace &`
1. enable the extension with the gnome-tweak-tool 

What? give me code!

          cd /tmp 
          git clone https://github.com/negesti/gnome-shell-extensions-negesti.git delme
          mv delme/putWindow@clemens.lab21.org ~/.local/share/gnome-shell/extensions/
          gnome-shell --replace &
          gnome-tweak-tool


**Keyboard bindings**
------------------------------

Gnome Shell >= 3.4
---------------

Open https://extensions.gnome.org/local in your browser and open the preferences. (Keybindings
are collapsed by default)

If you want to use NUM-Pad 1-9 for moving around your windows make sure, the Numpad is enabled e.g. use the numbers instead of names (HOME, INSERT,...) i had some problems with the Named buttons.


**Default values**

After installing the extensions default bindings are loaded from the schema file: 
 
 * **put-to-center**      _&lt;Super&gt;KP_5_
 * **put-to-location**    _&lt;Super&gt;KP_0_
 * **put-to-corner-ne**   _&lt;Super&gt;KP_9_
 * **put-to-corner-nw**   _&lt;Super&gt;KP_7_
 * **put-to-corner-se** _&lt;Super&gt;KP_3_
 * **put-to-corner-sw** _&lt;Super&gt;KP_1_
 * **put-to-side-n** _&lt;Super&gt;KP_8_
 * **put-to-side-s** _&lt;Super&gt;KP_2_
 * **put-to-side-e** _&lt;Super&gt;KP_6_
 * **put-to-side-w** _&lt;Super&gt;KP_4_
 * **put-to-left-screen** _&lt;Super&gt;&lt;Shift&gt;Left_
 * **put-to-right-screen** _&lt;Super&gt;&lt;Shift&gt;Right_

Gnome Shell 3.2
---------------
Start gconf-editor

 * if it is not installed on your system run `sudo apt-get install gconf-editor`

Navigate to _/apps/metacity/window_keybindings

* or run `gconf-editor /apps/metacity/window_keybindings`

now you should see keybinding for: 

    move_to_workspace_1      // used for move to "configure location"
    move_to_center,
    move_to_corner_ne, move_to_corner_se, move_to_corner_sw, move_to_corner_nw
    move_to_side_n, move_to_side_e, move_to_side_s, move_to_side_w

If you want to use NUM-Pad 1-9 for moving around your windows don't forget the "_" e.g.KP_1, KP_2, ..., KP_HOME,KP_INSERT,.... If you want to use the numpad I recommend to use the numbers instead of names (HOME, INSERT,...) depending on your keyboard and distro "HOME" is not working (in metacity).

If you are not sure, whats the name of the key you want to use, find it out with xev:

Sample Return for Numpad 1 (KP_1): 

    KeyPress event, serial 32, synthetic NO, window 0x2800001,
       root 0x15d, subw 0x0, time 17466020, (139,112), root:(141,168),
       state 0x10, keycode 87 (keysym 0xffb1, **KP_1**), same_screen YES,
       ... 


The gconf-editor says about keybindings:


    The format looks like "<Control>a" or "<Shift><Alt>F1". The parser is fairly liberal and
    allows lower or upper case, and also abbreviations such as "<Ctl>" and "<Ctrl>". If you 
    set the option to the special string "disabled", then there will be no keybinding for 
    this action.


### "automatic" using gconftool (or gconftool-2)

Use these commands to set the bindings to <super> + numpad numbers: 

    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_workspace_1 "<super>KP_0"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_center "<super>KP_5"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_corner_ne "<super>KP_9"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_corner_nw "<super>KP_7"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_corner_se "<super>KP_3"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_corner_sw "<super>KP_1"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_side_n "<super>KP_8"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_side_s "<super>KP_2"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_side_e "<super>KP_6"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_side_w "<super>KP_4"
* * *
