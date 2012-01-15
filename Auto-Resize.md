**Please note this is a very early version of this feature and will have bugs!**

**It will be available at extensions.gnome.org when its fully tested and stable**


Define "prefered size and location" that allows to move windows to aconfigured location or circle between multiple configured locations.

e.g. 
<super>KP_0 -> move to primary and maximize
<super>KP_0 -> move to second and resize to w: 90% and h: 100%

It should be possible to let the shell/extension move windows when they are created.

- - - 

**Change Log**

***Jan, 15 2012***

* position (x, y, width and height) are expected as integers between 0 and 100
* move to other screen and maximize works
* simple config UI (python)

- - -

**Current Status**

* The configuration is stored in "putWindow.json" in the extension directory. 
* As the binding makes no sense in gnome-shell, "move_to_workspace_1" is used as the keybinding and must be configure manually. (I am using <Super>KP_0)
 `gconf-editor /apps/metacity/window_keybindings`
* The configuration may not be self explaining: 


```
{
  "locations": {
    "Terminator": {                   // the name of app
      "lastPosition": "0",            // required to cicle between the location
      "autoMove": "false",            // should it be moved when created?
      "positions": [{         // the relevant stuff       
        "screen": "0",               // on which screen?
        "width": "85",               // the width in %
        "height": "100",             // the height in % (1 will maximize the window)
        "x": "15",                   // the x position in %. -> 15% away from the left edge
        "y": "0"                     // the y position in %
       },{
         "screen": "100",
         "width": "70",
         "height": "100",
         "x": "30",
         "y": "0"
       }]
    },"Firefox": {
      "lastPosition": "0",
      "autoMove": "false",
      "positions": [{
        "screen": "100",
        "width": "70",
        "height": "100",
        "x": "30",
        "y": "0"
      }]
    }
  }
}
```

**How to get the name of an application?**

_This may change in future!_

Currently the extension uses "Meta.Window.get_wm_class" to get the application name. This works fine for most applications, but fails for applications like skype. For skype get_wm_class returns "skype" for the main window and for all chat windows. 

__Option 1:__

1. focus the window 
2. open LookingGlas (alt + f2 "lg")
3. run `global.display.focus_window.get_wm_class()`

__Option 2:__

1. open LookingGlas (alt + f2 "lg")
2. Go to the "Windows" tab
3. "wmclass" is what you are looking for

- - -



**TODOs**

* Using "get_wm_class()" is no good way to get the app name (skype mainwindow and chatwindow both return "skype")
* reload config without restarting the extension/shell
* an easy way to get the app name, 


**Connected Issues:**

* [move window when created](https://github.com/negesti/gnome-shell-extensions-negesti/issues/8)
* [add additional sizes](https://github.com/negesti/gnome-shell-extensions-negesti/issues/4)