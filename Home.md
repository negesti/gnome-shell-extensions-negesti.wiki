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
    1. Switch to branch "develop"
1. copy the putWindow@clemens.lab21.org folder to ~/.local/share/gnome-shell/extensions/
1. restart the shell
    1. Using "run command": Alt + F2, r
    1. In a terminal: `gnome-shell --replace &`
1. enable the extension with the gnome-tweak-tool 

What? give me code!

          cd /tmp 
          git clone https://github.com/negesti/gnome-shell-extensions-negesti.git delme
          cd delme
          git checkout develop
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
 * **put-to-left-screen** _&lt;Super&gt;Left_
 * **put-to-right-screen** _&lt;Super&gt;Right_

[Keyboard settings in gnome-shell < 3.2](gnome-shell-3.2)