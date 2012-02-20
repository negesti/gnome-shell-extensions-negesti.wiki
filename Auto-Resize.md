Define "prefered size and location" that allows to move windows to a configured location or circle between multiple configured locations.

e.g. 

<super>KP_0 -> move to primary and maximize

<super>KP_0 -> move to second and resize to w: 90% and h: 100%

- - - 

**Change Log**

***Feb, 20 2012***

 * Added the posibility to configure location for Application "All"
  * if no app specific config is found, "All" will be used
 * fixed the cancel button (settings ui is recreated, changes are reverted)

***Feb, 17 2012***

* Open Settings UI with a Button in Panel or StatusMenu
* configure center and side width/height
* add/delete apps and positions for apps
* extension/shell reload not necessary to use edited config
 * Click close, test your settings, open Settings, save :)

***Jan, 15 2012***

* position (x, y, width and height) are expected as integers between 0 and 100
* move to other screen and maximize works
* simple config UI (python)

- - -


**Current Status**

* The configuration is stored in "putWindow.json" in the extension directory. 
* As the binding makes no sense in gnome-shell, "move_to_workspace_1" is used as the keybinding and must be configure manually. (I am using <Super>KP_0)
 `gconf-editor /apps/metacity/window_keybindings`
* The configuration can be edited using the settings window
* It is possible to let the extension move windows when they are created



**How to add a new application?**

1. Make sure the application is running
1. Open the settings ui
1. configure & save


- - -

**TODOs**

* Using "get_wm_class()" is no good way to get the app name (skype mainwindow and chatwindow both return "skype")
* Translate the ui
* There is a button to add config for "All" Applications, but it is not handled in the extension


**Connected Issues:**

* [move window when created](https://github.com/negesti/gnome-shell-extensions-negesti/issues/8)
* [add additional sizes](https://github.com/negesti/gnome-shell-extensions-negesti/issues/4)


- - -

**Sample Config _(you dont have to edit it manual)_**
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