First Steps
===========

Fly an aircraft by hand, with a gamepad or the keyboard. ArduPilot, which comes
with PteroSim, flies it under your sticks as it would a real one.

When it starts, PteroSim offers a tutorial that leads you through the same steps.
**Menu** |rarr| **Tutorial** opens it later.

Place an aircraft and take off
------------------------------

1. In the **Outliner** on the right, click **+ Add** and drag an aircraft, such
   as ``F450``, from the **Place** list onto the ground. A click on its name
   places it for you, always in the same spot, so drag the second one. Aircraft
   can be placed only while the simulation is stopped.

   .. image:: Images/outliner_add.jpg
      :alt: The + Add menu of the Outliner with the Place list
      :class: no-float-left

2. Click **Start** in the bar at the top.

3. Press ``P`` to take the controls.

4. Press ``Enter`` to arm the motors. If they do not arm, the display says why.
   A copter that stays on the ground with the throttle down stops its motors after
   10 seconds: press ``Enter`` again.

5. Hold ``Space``, or the left stick up, and a copter takes off. The throttle
   stays where you leave the keys: tap ``Left Ctrl`` until the display shows
   **THR** near 50 %, and in the **ALTITUDE HOLD** mode it holds its height. An
   airplane needs a run first: open the throttle in the same way, and pull the
   nose up with ``S``, or the right stick down, once it is fast.

   .. image:: Images/manual_flight.jpg
      :alt: F450 in the air with the flight display
      :class: no-float-left

6. Press ``Esc`` to leave the aircraft. ``P`` takes the controls again.

After a crash press ``R``: you are back at the start, armed and at the controls.

Keys and buttons
----------------

These are the defaults. Change them under **Menu** |rarr| **Settings…** |rarr|
**Controls**, see :doc:`settings`, all but ``Esc``, ``F11``, the sticks and the mouse. The letters are
those of a US keyboard: on another one the keys keep their places, and
**Controls** shows their names. The gamepad's buttons are named as on an Xbox
gamepad.

.. list-table:: Fly the aircraft
   :header-rows: 1
   :widths: 40 30 30

   * - Action
     - Keyboard
     - Gamepad
   * - Take the controls, then go to the next aircraft
     - ``P``
     - Start
   * - Leave the aircraft
     - ``Esc``
     -
   * - Arm or disarm
     - ``Enter``
     - A
   * - Throttle up / down
     - ``Space`` / ``Left Ctrl``
     - Left stick up / down
   * - Turn left / right
     - ``Q`` / ``E``
     - Left stick left / right
   * - Fly forward / back
     - ``W`` / ``S``
     - Right stick up / down
   * - Fly left / right
     - ``A`` / ``D``
     - Right stick left / right
   * - Next flight mode
     - ``M``
     - Y
   * - Flight mode 1 to 6
     - ``1`` to ``6``
     -
   * - Next camera
     - ``Tab``
     - X
   * - Start over
     - ``R``
     - Back
   * - Raise or lower the landing gear
     - ``G``
     -
   * - Open or close the gripper
     - ``J``
     - Right bumper
   * - Select the next gripper
     - ``H``
     - Left bumper

The gripper takes a load within its reach. To put a load in the scene, drop a
``.glb`` file from your file manager onto the ground before you click **Start**.

.. list-table:: Move the camera while you fly no aircraft
   :header-rows: 1
   :widths: 40 60

   * - Action
     - Keyboard and mouse
   * - Forward / back
     - ``W`` / ``S``
   * - Left / right
     - ``A`` / ``D``
   * - Up / down
     - ``Space`` or ``E`` / ``Q``
   * - Look around
     - Hold the right mouse button
   * - Faster / slower
     - Mouse wheel, or ``+`` / ``-``

``F11`` switches between the window and the full screen.

What the screen shows in flight
-------------------------------

The flight display shows the flight mode, whether the aircraft is armed, its
height above the start, its climb rate, the throttle, the battery, the gripper,
and the way and the distance back to the start.

``Tab`` steps through the views: the camera behind the aircraft, the camera mast
on the ground, and the aircraft's own cameras. Add more masts with **+ Add**
|rarr| **Camera mast**; **Watches** sets the aircraft a mast follows. An aircraft
with a camera marked ``fpv`` in its :doc:`sensors <editor/sensors>`, the F450 for
one, has a first-person view with an on-screen display:

.. image:: Images/first_person_view.jpg
   :alt: First-person view of the F450 with its on-screen display
   :class: no-float-left

Fly with your own autopilot
---------------------------

**Control source**, in the details of the selected aircraft, sets what flies it.
Choose it while the simulation is stopped:

.. image:: Images/control_source_panel.png
   :alt: Details of the selected aircraft with its control source
   :class: no-float-left

- **Manual**: your sticks, through the built-in ArduPilot. An aircraft placed
  from the Outliner starts with it if it has an ArduPilot profile.
- **PX4**: PX4 that you run, see :doc:`sitl_simulation_px4`.
- **ArduPilot**: ArduPilot that you run, see :doc:`sitl_simulation_ardupilot`.
- **BetaFlight**: Betaflight that you run, see :doc:`sitl_simulation_betaflight`.

The same details show the aircraft's path (**Draw path**), and the fence that a
ground station gave your autopilot as walls (**Show geofence**).

.. |rarr| unicode:: U+2192
