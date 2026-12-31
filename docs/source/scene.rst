Scene
=====

The scene is the level, the place on the planet where it stands, the weather,
and the time of day. Select **Scene Manager** in the **Outliner** to set them:

.. image:: Images/scene_manager.png
   :alt: Settings of the Scene Manager
   :class: no-float-left

Level
-----

Choose the level in the bar at the top. **Airbase** is a military airfield.
**Earth (3D tiles)** and **Mars (3D tiles)** stream the terrain of the planet and
need a Cesium ion token, see :doc:`cesium_ion`. Opening a level removes the
aircraft from the scene.

A level of your own, made in Unreal Engine, appears in the same list. The
`PteroSim Level Kit <https://github.com/PteroLabsAI/PteroSimLevelKit>`_ turns a map
into a pak file, which goes into the ``PteroSim/Mods/`` folder of the release. The
kit also adds effects of your own, such as a rocket plume, to a vehicle.

Place on the planet
-------------------

**Latitude**, **Longitude**, and **Altitude, m** under **Geo reference** say where
the level stands. **Apply origin** moves it there. GPS, the magnetic field, and the
position of the sun follow. The origin can be moved only while the simulation is
stopped.

Weather
-------

**Preset** sets the sky, the rain, the snow, and the dust. It changes what the
cameras see and does not move the aircraft. Available on Earth: clear skies, partly
cloudy, cloudy, overcast, foggy, light rain, rain, thunderstorm, light snow, snow,
blizzard, and dust. Mars has no rain or snow.

**Wind, kts** and **Wind direction** push every aircraft. The direction is where the
wind blows from, in degrees from true north: 90 is a wind from the east.

**Turbulence** adds gusts:

- **Culp** takes a gain and a rate.
- **Milspec** and **Tustin** follow the Dryden spectrum of MIL-F-8785C and take a
  severity from 1 to 7: 3 is light, 4 is moderate, and 6 is severe. They need a
  steady wind to act near the ground.

Wind and turbulence need an Edu or Pro license, see :doc:`licenses`.

Time of day
-----------

**Date**, **Hour**, and **Minute** are the local time at the origin, and the sun
stands accordingly. The clock runs with the simulation.

From Python
-----------

.. code-block:: python

   from datetime import datetime

   from pterosim import PteroSim

   with PteroSim() as sim:
       sim.set_weather("overcast")
       sim.set_wind(speed_ms=5.0, from_deg=270.0)
       sim.set_turbulence("milspec", severity=3)
       sim.set_start_time(datetime(2026, 6, 21, 18, 30))

       print(sim.get_weather())
       for level in sim.levels():
           print(level)

``open_level()`` opens a level by the path that ``levels()`` gives. See
:doc:`python_api` for the other calls.
