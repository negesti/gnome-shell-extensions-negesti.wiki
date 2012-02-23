Please checkout the README files for the extensions

## putWindow

If you enable this extension the metacity move window keybindings are replaced to 
work more like the compiz put window plugin.

Fastrizwaan has created a: [video at youtube](http://www.youtube.com/watch?v=2XTdRSXoTMc): Thanks!

*  [Auto Resize](https://github.com/negesti/gnome-shell-extensions-negesti/wiki/Auto-Resize)


### Manual Install
The extension does not require any addional libraries. The only requirement is, 
that the keyboard bindings are defined in apps/metacity/window_keybindings

1. Checkout the sources
1. copy the files to ~/.local/share/gnome-shell/extensions/putWindow@clemens.lab21.org
1. enable the extension with the gnome-tweak-tool 

#### Settings the keyboard bindings

### Manual using gconf-editor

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

Use this commands to set the bindings to <super> + numpad numbers: 

    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_workspace_1 "<super>KP_0"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_center "<super>KP_5"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_corner_ne "<super>KP_9"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_corner_nw "<super>KP_7"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_corner_se "<super>KP_3"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_corner_sw "<super>KP_1"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_side_n "<super>KP_8"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_side_s "<super>KP_2"
    gconftool -t string  -s /apps/metacity/window_keybindings/move_to_side_e "<super>KP_6"
    gconftool2 -t string  -s /apps/metacity/window_keybindings/move_to_side_w "<super>KP_4"
* * *
### Troubleshouting

##### Check that the keyboard bindings are defined correctly

When you disable the extension the keyborad bindings can be used by metacity 

1. disable the extension 
1. logout (Disabling the extension can not restore the default actions).
1. When you login again, it is possible to move windows to north, east, south and west using the bindings you defined with gconf-editor. 
 * This is the default metacity behaviour and is not connected to this extension.

* * *
