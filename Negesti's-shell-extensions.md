> **putWindow** 

If you enable this extension the metacity move window keybindings are
replaced and windows are moved and resized.

- move_to_side_n.... move to north edge, height: 50% width 100%
- move_to_side_e.... move to easth edge, height: 100% width 50%
- move_to_side_s.... move to south edge, height: 50% width 100%
- move_to_side_w.... move to west  edge, height: 100% width 50%

- move_to_corners: widht 50% height 50%
-- ne, se, sw, nw
- move_to_center widht 50% height 50% 

Modify the keybindings using gconf-editor. The Treenode is apps.metacity.window_keybindings.

_TODO_

* fix multi screen setup. When you use 2 screens, only the right screen is used for moving and resizing.
* Windows that were snapped to the edge using the mouse are not moved
* move_to_center should maximize the window if it is already centered and correctly sized (e.g. press twice to maximize)


***

> **SimpleMenu** 

Adds a SimpleMenu to the topbar which can be modified editing the file simpleMenu.json and pressing "Rebuild Menu" (dont restart gnome-shell)

Config options (simpleMenu.json)

* key_binding --  run_command_1
 * Open the menu using keybinding 
* hide_ally -- true
 * Hide the accessability Icon on startup
* terminal --  terminator -x
 * Terminal command to execute if menu entry has terminal true
* editor --  gedit         
 * Editor to open with Menu - Utils - Edit Menu
* position -- center        
 * Place the menu in the center box (right of the clock) all other values show 
the menu in the right box
* items  {display: "string", terminal: "boolean", command: "runme"}
 * An Array of entries to show in menu. See putWindow/README for examples