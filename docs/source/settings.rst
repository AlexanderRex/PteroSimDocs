Settings
========

**Menu** |rarr| **Settings…** at the top left opens the settings. A change applies at
once and is saved when the window closes. The settings are kept in the folder of the
release, ``<release>/PteroSim/Saved``, so a new release starts with the defaults.

Graphics
--------

.. image:: Images/settings_graphics.png
   :alt: Graphics page of the settings
   :class: no-float-left

**Quality** sets every group below it at once: **Low**, **Medium**, **High**, or
**Epic**. The default is **Epic** with **Global illumination** and **Reflections** at
**Medium**. The badge beside the buttons shows **Default**, or **Custom** after a
change to a single group.

**Render scale** sets the resolution of the 3D view as a share of the window, from
50 to 100 %. **Auto** chooses it by the size of the window. The panels and the text stay sharp.

Camera sensors use the same quality levels, at their own resolution. Keep the levels
the same between runs if you compare images or train on them.

Display
-------

.. image:: Images/settings_display.png
   :alt: Display page of the settings
   :class: no-float-left

**Window mode**
   **Borderless** fills the screen at the monitor's own size. **Fullscreen** can also
   run at another size. If its picture is cut or missing, press ``Esc`` and then
   ``F11``. **Windowed** is a window that you can drag to any size.

**Resolution**
   The size of the picture, grouped by the shape of the screen.

**VSync**
   Shows a frame only when the monitor is ready for it, which removes the tearing of
   the picture.

**Frame limit**
   60, 90, or 120 frames per second, or no limit.

A camera sensor takes at most one picture per frame. **VSync** and **Frame limit**
therefore limit the camera sensors too: leave both off when a camera must be faster
than the monitor.

Sound
-----

**Master volume** sets the volume of the whole program. Click the speaker to mute it.

Controls
--------

.. image:: Images/settings_controls.png
   :alt: Controls page of the settings
   :class: no-float-left

Choose **Keyboard** or **Gamepad**, click a cell, and press the key or button to put
there. ``Esc`` cancels. An action can have two keys on the keyboard. A key that already
belongs to another action is taken from it, and the line at the bottom says from which
one. The cross clears a cell. :doc:`first_steps` lists the default keys.

Privacy
-------

**Send crash reports and usage data** is your choice. PteroSim asks once, sends
nothing before you answer, and you can change the answer here at any time.

When it is on, PteroSim sends:

- after a crash or an internal error: the call stack, the version, the operating
  system, the processor, the memory, and the graphics card;
- when PteroSim starts, and whether the session ended in a crash;
- in the free version, which features you used: PX4, ArduPilot, Betaflight or manual
  control, a vehicle of your own, a script, the vehicle editor, and a paid feature
  you tried.

It never sends names, files, or flight paths. The license check does not depend on
this setting, see :doc:`licenses`.

.. |rarr| unicode:: U+2192
