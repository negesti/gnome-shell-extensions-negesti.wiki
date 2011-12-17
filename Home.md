Please checkout the README files for the extensions

## putWindow

For a basic explanation of the extension plz have a look at the readme. 

If you prefer to watch a video:

Thank fastrizwaan he created a [video at youtube](http://www.youtube.com/watch?v=2XTdRSXoTMc) and postet it at [extensions.gnome.org](https://extensions.gnome.org/extension/39/put-windows/ )

### Manual Install
The extension does not require any addional libraries. The only requirement is, 
that the keyboard bindings are defined in apps/metacity/window_keybindings

1. Checkout the sources

1. copy the files to ~/.local/share/gnome-shell/extensions/putWindow@clemens.lab21.org

1. enable the extension with the gnome-tweak-tool 


### Troubleshouting

##### Check that the keyboard bindings are defined
Start gconf-editor

 * if it is not installed on your system run `sudo apt-get install gconf-editor`

Navigate to _/apps/metacity/window_keybindings_

* or run `gconf-editor /apps/metacity/window_keybindings`

now you should see keybinding for move_to_center, move_to_corner_ne,....

If you want to use NUM-Pad 1-9 for moving around your windows don't forget the "_" e.g.KP_1, KP_2, ..., KP_HOME,KP_INSERT,.... If you want to use the numpad I recommend to use the numbers instead of names (HOME, INSERT,...) depeding on your keyboard and distro "HOME" is not working (in metacity)


Check the values and the description: 

`
The format looks like "<Control>a" or "<Shift><Alt>F1". The parser is fairly liberal and allows lower or upper case, and also abbreviations such as "<Ctl>" and "<Ctrl>". If you set the option to the special string "disabled", then there will be no keybinding for this action.
`

##### Check if metacity can move your windows
Please disable the extension and logout (Disabling the extension can not restore the default actions).

When you login again, it is possible to move windows to north, east, south and west using the bindings you defined with gconf-editor. This is the default metacity behaviour and is not connected to this extension.

***

### Known Issues

##### Window Position if "Auto-Hide Top Panel" is enabled
[Auto-Hide TopPanel](https://extensions.gnome.org/extension/42/auto-hide-top-panel/) is a really nice extension that hides the top panel and only shows it on mouse over. 
Currently the top panel height is hard coded in the extension. This results in a really ugly gab if you move a window to "Top left" or "Top right". 

As a workaround for the problem you can correct the offset in extension.js
* open a extension.js 
 * `vim ~/.local/share/gnome-shell/extensions/putWindow@clemens.lab21.org/extension.js`
* go to line#32 and change
 {_topBarHeight: XY,}
 to 
 {_topBarHeight: 0,}
* restart gnome-shell (logout, alt+f2 "r", or `gnome-shell --replace &`)




> **SimpleMenu** 
https://github.com/negesti/gnome-shell-extensions-negesti/tree/master/simpleMenu@clemens.lab21.org

Adds a SimpleMenu to the topbar which can be modified editing the file simpleMenu.json and pressing "Rebuild Menu" (dont restart gnome-shell)