PteroSim Documentation
======================

Welcome to the PteroSim documentation.

.. image:: Images/pterosim_hero.png
   :alt: PteroSim F450 quadcopter
   :align: left
   :width: 100%

Start here
----------

:doc:`getting_started` — System requirements, download, and the Python SDK.

:doc:`first_steps` — Place an aircraft and fly it by hand; keys and buttons.

:doc:`settings` — Graphics, display, sound, keys, and what PteroSim sends about itself.

:doc:`licenses` — What Free, Edu and Pro allow, and how to enter a key.

:doc:`troubleshooting` — The log, connections, and what to check first.

Build Your Own Vehicle
----------------------

:doc:`own_aircraft` — From an empty scene to the first flight, step by step.

:doc:`editor/index` — Every section of the vehicle editor, and
:ref:`place its sensors and components with the gizmo <vehicle-placement-gizmo>`.
The files of an aircraft are shown in
`PteroSimAircrafts <https://github.com/PteroLabsAI/PteroSimAircrafts>`_.

Scene
-----

:doc:`scene` — Levels, the place on the planet, weather, wind, and the time of day.

:doc:`own_level` — Make a map in Unreal Engine and fly over it, step by step.

:doc:`cesium_ion` — Connect PteroSim to Cesium ion and open Earth, Mars, and other tiled worlds.

`PteroSim Level Kit <https://github.com/PteroLabsAI/PteroSimLevelKit#an-effect-for-a-vehicle>`_ —
Make an effect of your own in Unreal Engine, such as a rocket plume, and put it on a vehicle.

SITL Simulation
---------------

:doc:`sitl_simulation_px4` — PX4 SITL workflow with QGroundControl.

:doc:`sitl_simulation_ardupilot` — ArduPilot SITL single-instance and multi-instance launches.

:doc:`sitl_simulation_betaflight` — Betaflight SITL: build, first flight, the Betaflight App, and scripts.

Python
------

:doc:`python_guide` — A first script, camera frames, step mode, and ROS 2.

:doc:`python_api` — Every call of the Python SDK.

`PteroSimScripts <https://github.com/PteroLabsAI/PteroSimScripts>`_ — Example
scripts: cameras, two ArduPilot drones, weather, reinforcement learning, ROS 2.

Headless & Automation
---------------------

:doc:`headless` — Windowless runs for CI, Docker, and RL: render flags and headless EULA consent.

What changed in each release is on the `releases page
<https://github.com/PteroLabsAI/PteroSim-UAV-Simulator/releases>`_.

.. toctree::
   :maxdepth: 1
   :hidden:

   getting_started
   first_steps
   settings
   licenses
   troubleshooting
   own_aircraft
   editor/index
   scene
   own_level
   cesium_ion
   sitl_simulation_px4
   sitl_simulation_ardupilot
   sitl_simulation_betaflight
   python_guide
   python_api
   headless
