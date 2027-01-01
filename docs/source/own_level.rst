Your Own Level
==============

This page takes a map from an empty Unreal Engine level to a flight over it. The
example is a small airfield: a runway, a hangar, and a tower. Your own map can use any
meshes, for example a pack from Fab or a model of a real site.

PteroSim loads the map as a level pak, a folder that you copy into the release. The
`PteroSim Level Kit <https://github.com/PteroLabsAI/PteroSimLevelKit>`_ makes that pak.
You need neither the source code of PteroSim nor any C++.

.. image:: Images/own_level_flight.jpg
   :alt: An F450 over the airfield built on this page
   :class: no-float-left

What you need
-------------

- **PteroSim 0.6.0 or later**, unpacked. A pak works in the release that it was made
  for, see `Move to a new release of PteroSim`_.
- **Unreal Engine 5.8.** On Windows, install it from the Epic Games Launcher. On Linux,
  use Epic's Linux build.
- **Python 3.10 or later.**
- **Git**, or the ZIP file of the kit from GitHub.

The commands below are for PowerShell on Windows, with Unreal Engine in
``C:\Program Files\Epic Games\UE_5.8`` and PteroSim in ``C:\PteroSim``. Replace these
paths with yours. The PteroSim folder is the one that holds ``PteroSim.exe``.

On Linux, run ``python3``, pass ``--platform Linux``, give the folder that holds
``PteroSim.sh``, and end the lines with ``\`` instead of the backtick.

1. Get the kit
--------------

.. code-block:: console

   git clone https://github.com/PteroLabsAI/PteroSimLevelKit
   cd PteroSimLevelKit

2. Try the example
------------------

The kit comes with a small example level. Make its pak first: this checks that the
engine, Python, and the paths are right, and creates the Unreal project of the kit,
``PteroSimLevelKit.uproject``.

1. Run this in the folder of the kit:

   .. code-block:: console

      python tools/build_pak.py --level Example --platform Win64 `
        --engine "C:\Program Files\Epic Games\UE_5.8" `
        --pterosim "C:\PteroSim"

   It takes about a minute, or longer the first time, and ends with ``Level pak ready``
   and the path of the pak, ``out\Win64\Example``.

2. Create the folder ``Mods`` in ``C:\PteroSim\PteroSim``, next to ``Content`` and
   ``PteroSimAircrafts``, and copy the folder ``Example`` into it.
3. Start PteroSim and open the **Level** list in the bar at the top. It shows **Example
   level**.

3. Make the map
---------------

Create the level
^^^^^^^^^^^^^^^^

1. Open ``PteroSimLevelKit.uproject`` in Unreal Engine 5.8.
2. Choose **File** |rarr| **New Level…** |rarr| **Empty Level**. The **Open World**
   templates do not fit: a level pak cannot use World Partition.
3. Save the level in the ``Content`` folder, for example as ``Airstrip`` in
   ``Content/Maps``.
4. The view is black, because the level has no light and must not have any: PteroSim
   brings the sun and the sky. To see what you build, change **Lit** to **Unlit** at the
   top of the view, or press ``Alt+3``.

Leave the plugins and the **Project Settings** of this project as they are: each run of
the kit's scripts puts back those of PteroSim.

Add the ground and the runway
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Open **Window** |rarr| **Place Actors**, drag a **Cube** into the view, and set its
**Location** and **Scale** in **Details**. Unreal Engine measures in centimetres, and
the cube has a side of 1 m, so its scale is its size in metres.

.. list-table::
   :header-rows: 1
   :widths: 25 35 40

   * - Object
     - Location, cm
     - Scale
   * - Ground
     - 0, 0, -50
     - 2000, 2000, 1
   * - Runway
     - 0, 0, 0
     - 1000, 30, 0.1

This is a field of 2 by 2 km with a runway of 1000 by 30 m. Add the buildings and the
markings in the same way, or use meshes of your own, and give each object a material.

In PteroSim, **X** points east, **Y** south, and **Z** up. The runway above therefore
runs from west to east.

Add the start
^^^^^^^^^^^^^

Drag a **Player Start** from **Place Actors** onto the runway, for example to -43000, 0,
100. An aircraft that you click in the **Place** list of PteroSim stands there, on the
highest surface at that point, so keep the start out from under a roof. Its nose points
along **X**, whichever way the **Player Start** is turned. On a map without a **Player
Start** the aircraft stands at X 0, Y 0, and the map needs ground there.

.. image:: Images/own_level_editor.png
   :alt: The airfield in Unreal Engine, in the Unlit view, with the Player Start selected
   :class: no-float-left

Check the map
^^^^^^^^^^^^^

- **Collision.** An aircraft stands only on meshes whose collision blocks
  ``WorldStatic``. The collision preset **BlockAll** does, and a new cube has it. A mesh
  of your own needs no collision shapes, because the aircraft stands on its triangles.
  Only a mesh set to **Use Simple Collision As Complex** needs simple collision.
- **No sky.** Remove the sun, the sky light, the sky, the fog, the clouds, and every
  post-process volume without bounds. Maps from Fab usually have them.
- **No World Partition and no External Actors.**

Save everything and close the editor.

4. Make the pak
---------------

Run this in the folder of the kit:

.. code-block:: console

   python tools/make_pak.py --map /Game/Maps/Airstrip --name Airstrip `
     --planet Earth --origin 47.397742 8.545594 535 `
     --engine "C:\Program Files\Epic Games\UE_5.8" `
     --pterosim "C:\PteroSim" --platform Win64 --install

``--map``
   The path of the map. Right-click the map in the **Content Browser** and choose **Copy
   Package Path**. ``Content`` is called ``/Game`` there.

``--name``
   The name of the pak and of the level in PteroSim: letters, digits, and underscores,
   starting with a letter. Each pak needs its own.

``--planet``
   ``Earth``, ``Mars``, or ``Moon``.

``--origin``
   Where the point 0, 0, 0 of the map stands: latitude and longitude in degrees, and
   altitude in metres.

``--install``
   Copies the pak into ``PteroSim\Mods``. Close PteroSim first. Without this option, copy
   the folder ``out\Win64\Airstrip`` there yourself.

On Earth, the altitude is the height above the WGS84 ellipsoid and not above sea level.
To get it, add the height of the geoid to the height above sea level. `GeoidEval
<https://geographiclib.sourceforge.io/cgi-bin/GeoidEval>`_ gives the geoid height of any
place. In the example, 488 m above sea level and a geoid height of 47 m make 535 m.

The script checks the map, moves it with the meshes and materials it uses from
``Content`` to the folder ``Mods/Airstrip`` of the kit, and makes the pak. For the map on
this page it takes about a minute.

A pak cannot use the meshes or the materials of another pak. For a second map with the
same meshes, clone the kit again into another folder and start there from step 2.

5. Fly
------

1. Start PteroSim, open the **Level** list, choose **Airstrip**, and click **Load**.

   .. image:: Images/own_level_menu.png
      :alt: The Level list with Airstrip and Example level
      :class: no-float-left

2. Click **+ Add** in the **Outliner** and click an aircraft, such as ``F450``. It stands
   at the **Player Start**. Double-click **Camera mast 1** to see it.
3. Click **Start** and fly as on any other level, see :doc:`first_steps`.

Weather, wind, and the time of day are set in PteroSim, see :doc:`scene`. From Python,
open the level with ``sim.open_level("/Airstrip/Maps/Airstrip")``, see
:doc:`python_api`.

Change the map
--------------

Once the script has printed ``Moved ... packages from Content``, the map is no longer in
``Content``, even if the pak then fails. Open the map from **Plugins** |rarr| **Airstrip**
|rarr| **Maps** in the **Content Browser**. Save your changes, close the editor and
PteroSim, and run the command of step 4 with ``--map /Airstrip/Maps/Airstrip``.

Move to a new release of PteroSim
---------------------------------

Run the command of step 4 with ``--map /Airstrip/Maps/Airstrip`` and with the folder of
the new release after ``--pterosim``. Keep the folder of the kit: your map is in it.

Give the level to others
------------------------

Send them the folder ``PteroSim\Mods\Airstrip``. They copy it into the same place of
their PteroSim, which has to be of the same version and for the same operating system.

To make a pak for Linux on Windows, add **Linux** to the target platforms of Unreal
Engine in the Epic Games Launcher. Then run the command of step 4 with
``--map /Airstrip/Maps/Airstrip``, with ``--platform Linux``, and without ``--install``,
and copy the folder ``out\Linux\Airstrip``.

If something goes wrong
-----------------------

When the script stops, it says what to fix or where its log is. These cases need more:

``No vehicle can stand on ...``
   The mesh named there has no collision that blocks ``WorldStatic``. For a floor or a
   roof, give it the preset **BlockAll**. For grass or a fence you can ignore the message.

``there is no map /Game/Maps/Airstrip``
   An earlier run has moved the map. Use ``--map /Airstrip/Maps/Airstrip``.

The level is not in the **Level** list
   Restart PteroSim. Then search the log for ``PteroSimLevels:``, see
   :doc:`troubleshooting`.

.. |rarr| unicode:: U+2192
