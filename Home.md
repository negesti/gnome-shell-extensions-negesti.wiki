Please checkout the README files for the extensions

> **putWindow** 
https://github.com/negesti/gnome-shell-extensions-negesti/tree/master/putWindow@clemens.lab21.org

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

***

> **SimpleMenu** 
https://github.com/negesti/gnome-shell-extensions-negesti/tree/master/simpleMenu@clemens.lab21.org

Adds a SimpleMenu to the topbar which can be modified editing the file simpleMenu.json and pressing "Rebuild Menu" (dont restart gnome-shell)