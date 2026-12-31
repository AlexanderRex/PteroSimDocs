Python Guide
============

A script controls a running PteroSim: it places aircraft, starts and stops the
simulation, reads sensors, and drives motors. It runs on the same computer as
PteroSim. Install the SDK first, see :doc:`getting_started`. Every call is
described in :doc:`python_api`.

First script
------------

This script places an F450 on the runway of the **Airbase** level, runs its
motors at 30 %, and reads its sensors:

.. code-block:: python

   import time

   from pterosim import PteroSim

   with PteroSim() as sim:
       sim.stop()
       drone = sim.spawn("F450", x=0, y=11600, z=100)
       drone.set_flight_stack("")
       for channel in drone.actuator_config().mappings:
           print(channel.channel, channel.type, channel.name)
       sim.start()

       drone.set_controls([0.3, 0.3, 0.3, 0.3, 0.0])
       time.sleep(2)
       print(sim.aircraft_status()[0].rpm)
       print(drone.imu())
       print(drone.gps())

       sim.stop()
       drone.remove()

- ``x``, ``y``, and ``z`` are Unreal Engine coordinates in centimetres. The
  aircraft stands on the ground under the point. Give ``lat``, ``lon``, and
  ``alt`` instead to place it by geographic coordinates.
- ``set_flight_stack("")`` takes the autopilot off, so the motors listen to the
  script. ``actuator_config()`` lists the channels that ``set_controls`` takes.
  The F450 has four motors and a gripper.
- Aircraft can be placed and removed only while the simulation is stopped.

Fly with an autopilot
---------------------

``set_flight_stack("PX4")`` or ``set_flight_stack("ArduPilot")`` leaves the flying
to an autopilot that you run, see :doc:`sitl_simulation_px4` and
:doc:`sitl_simulation_ardupilot`. Command the autopilot over MAVLink, for example
with MAVSDK or pymavlink, and use this SDK for the scene, the sensors, and the
true state of the aircraft.

Save camera frames
------------------

``camera()`` returns the next frame of a camera as a NumPy array in BGR order,
which OpenCV takes as it is. This script needs ``pip install opencv-python``:

.. code-block:: python

   import cv2

   from pterosim import PteroSim

   with PteroSim() as sim:
       sim.stop()
       drone = sim.spawn("F450", x=0, y=11600, z=100)
       drone.set_sensor_param("camera", image_width=1280, image_height=720)
       sim.start()

       for i in range(10):
           frame = drone.camera("camera")
           cv2.imwrite(f"frame_{i:03d}.png", frame.image)
           print(frame.sequence_number, frame.timestamp)

       sim.stop()
       drone.remove()

``list_sensors()`` gives the names of the aircraft's sensors. The size of the
frame can be set only before ``start()``. ``timestamp`` is the simulation time of
the frame, the same clock as in ``imu()`` and ``gps()``.

For video, let the camera stream instead of asking for each frame.
``set_sensor_param("camera", stream=True)`` before ``start()`` sends H.264 over RTP,
and ``RawStream`` reads the lossless ``raw_stream``. See :doc:`python_api`.

Reinforcement learning: step mode
---------------------------------

In step mode the aircraft move only when the script steps them. With a Pro license
they go as fast as the processor allows, without it no faster than real time. Every
aircraft is one environment:

.. code-block:: python

   import numpy as np

   from pterosim import PteroSim

   with PteroSim() as sim:
       sim.stop()
       drone = sim.spawn("F450", x=0, y=11600, z=100)
       drone.set_flight_stack("")
       sim.start()

       with sim.enter_step_mode() as mode:
           result = mode.reset(seeds=range(mode.num_envs))
           actions = np.full((mode.num_envs, mode.action_size), 0.55, np.float32)
           for _ in range(100):
               result = mode.step(actions, steps=10, reset=result.crashed)
           print(mode.observation_fields)
           print(result.env_sim_time, result.observations[0])
           mode.reset(mask=result.crashed)

       sim.stop()
       drone.remove()

- ``actions`` has one row for each aircraft and one column for each channel.
- ``steps=10`` holds the actions for ten physics steps.
- ``observations`` has one row for each aircraft; ``observation_fields`` names the
  columns.
- An environment that crashed stands still until it is reset.

All aircraft must have the same channels, and no flight stack may drive them.
The license sets how many aircraft there may be, see :doc:`licenses`. Run PteroSim
with ``-nullrhi`` to train without graphics, see :doc:`headless`.

`The reinforcement learning example
<https://github.com/PteroLabsAI/PteroSimScripts/tree/main/reinforcement_learning>`_
trains an F450 to take off and hover with Stable-Baselines3.

ROS 2
-----

`pterosim_cameras.py
<https://github.com/PteroLabsAI/PteroSimScripts/blob/main/python_examples/pterosim_cameras.py>`_
flies a ring of x500 on PX4 and publishes their cameras as ROS 2 topics. PX4 and
ArduPilot connect to ROS 2 by their own means, as on a real aircraft.
