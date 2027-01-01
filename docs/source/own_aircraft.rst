Your Own Aircraft
=================

This page takes a small quadcopter from an empty scene to its first flight. The
figures are those of a real aircraft, the 3DR Iris: replace them with your own. For a
plane, a VTOL, or a multicopter with another number of motors, read the page once and
then see `Start from a similar aircraft`_.

The video shows the Iris built in the editor and flown, in under two minutes:

.. raw:: html

   <iframe style="width: 100%; aspect-ratio: 16 / 9; border: 0; margin-bottom: 24px"
           src="https://www.youtube-nocookie.com/embed/21jje4Qebvk"
           title="Build a 3DR Iris in PteroSim and fly it" loading="lazy"
           allow="encrypted-media; picture-in-picture" allowfullscreen></iframe>

What you need
-------------

- The mass of the aircraft with its battery, and its moments of inertia. CAD programs
  report both.
- The positions of the motors and of the points that touch the ground, measured from
  the centre of mass.
- From the motor's data sheet: the speed constant (KV), the resistance, and the
  no-load current.
- For the propeller: the diameter and its thrust and power coefficients. The `UIUC
  Propeller Data Site <https://m-selig.ae.illinois.edu/props/propDB.html>`_ has
  wind-tunnel tables for many small propellers.
- The body and the propellers as ``.glb`` files in metres. Blender exports them; turn
  the nose to +Y in Blender. The aircraft does not start without a mesh for each
  propeller. For a first try, take ``F450_prop.glb`` and ``F450_prop_cw.glb`` from
  ``PteroSim/PteroSimAircrafts/F450/meshes`` in the release folder.

1. Create the aircraft
----------------------

1. With the simulation stopped, click **+ Add** |rarr| **New vehicle** in the
   **Outliner**.
2. Press ``F2``, type a name, and press ``Enter``. The aircraft gets a folder of the
   same name under ``PteroSim/PteroSimAircrafts``.
3. Double-click **Camera mast 1**: the view turns to the place where the aircraft
   stands. There is nothing to see there until step 7.
4. Double-click the aircraft to open its parts.

A new aircraft is a quadcopter in the X layout with the motors of an F450, three
contact points, an IMU, a GPS, and a barometer. It has no meshes and no battery. The
steps below replace what differs.

2. Mass
-------

Select **Mass** and enter the mass and the moments of inertia. For the Iris:

.. list-table::
   :widths: 40 60

   * - **Empty mass, kg**
     - 1.535
   * - **Ixx, kg·m²**, **Iyy, kg·m²**
     - 0.029125
   * - **Izz, kg·m²**
     - 0.055225

Leave **CG, m** at zero and measure everything else from the centre of mass. Fields:
:doc:`editor/mass_balance`.

3. Motors
---------

Select each motor and enter its **Location, m**: X points **aft**, Y right, Z up. The
front motors therefore have a negative X.

.. list-table::
   :header-rows: 1
   :widths: 30 40 30

   * - Motor
     - Location, m
     - Sense
   * - front right
     - -0.13, 0.22, 0.023
     - +1
   * - aft left
     - 0.13, -0.20, 0.023
     - +1
   * - front left
     - -0.13, -0.22, 0.023
     - -1
   * - aft right
     - 0.13, 0.20, 0.023
     - -1

Keep the order of the motors and their **Sense**: it is the one that ArduPilot and PX4
expect from a quadcopter in the X layout.

.. image:: Images/own_aircraft_motor.jpg
   :alt: The Iris on the runway with its front right motor selected
   :class: no-float-left

Now describe the motor itself:

1. Click **+** in the row under **Engine**.
2. Enter a name and the figures of the data sheet: **Max volts** 12.6, **Velocity
   constant** 850, **Coil resistance** 0.272, **No-load current** 0.45.
3. Click **Save**, then **All** in the same row, which gives the motor to all four.

And the propeller:

1. Click **+** in the row under **Thruster**.
2. Enter a name, **Polar inertia** 0.000064, and **Diameter** 10.
3. Scroll down to **Thrust coefficient** and **Power coefficient**, click **Start this
   table** in each, and add a row for each line of your data. **J** is the advance
   ratio, and the first row, J = 0, is the propeller at a standstill.
4. Click **Save**, then **All**.

.. list-table:: APC Slow Flyer 10x4.7
   :header-rows: 1
   :widths: 34 33 33

   * - J
     - Ct
     - Cp
   * - 0
     - 0.1230
     - 0.0497
   * - 0.199
     - 0.0953
     - 0.0459
   * - 0.376
     - 0.0660
     - 0.0401
   * - 0.576
     - 0.0206
     - 0.0268
   * - 0.657
     - 0
     - 0.0204

.. image:: Images/own_aircraft_propeller.png
   :alt: Power coefficient table of the new propeller
   :class: no-float-left

The definitions are saved in the ``Engines`` folder of the aircraft. Fields:
:doc:`editor/propulsion`.

4. Contact points
-----------------

Select each of the three contacts and enter where the legs touch the ground:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Contact
     - Location, m
   * - Front_Center
     - -0.127, 0, -0.0535
   * - Aft_Left
     - 0.125, -0.193, -0.0535
   * - Aft_Right
     - 0.125, 0.193, -0.0535

**Spring** and **Damping** suit an aircraft of one to two kilograms. Raise both in
proportion to the mass of a heavier one. Fields: :doc:`editor/gear`.

5. Battery
----------

Click **+ Add** |rarr| **Battery** and enter **Series** 3 and **Cell capacity, mAh**
3500. Without a battery the motors run on a constant voltage that never drops.
Fields: :doc:`editor/battery`.

6. Drag
-------

The starting aerodynamics give the aircraft drag and no lift: a drag coefficient of 1
over **Wing area, m²** under **Metrics**. For a multicopter, set the wing area to the
frontal area of the body. An aircraft with a wing needs coefficients of its own, see
:doc:`editor/aerodynamics`.

7. Meshes
---------

1. Select **Visual**, leave **Fixture** selected, and drop the ``.glb`` of the body on
   **Drop a .glb here**.
2. Select **Propeller** and drop a propeller four times: the counter-clockwise one for
   the motors with **Sense** +1, the clockwise one for those with -1.
3. Open each propeller in the list and choose its **Motor**. It moves to that motor.
   Correct **Position** and **Rotation** if the mesh does not sit on the shaft. The
   propellers of the F450 need **Rotation** 90, 0, 0; ``F450_prop.glb`` is the
   counter-clockwise one.

The body has to stand on its legs, and the propellers have to sit on the motors. If
they do not, compare the axes: a mesh uses X **forward**, while the motors and the
contacts use X **aft**. Fields: :doc:`editor/parts`.

8. Apply and fly
----------------

1. Click **Apply to FDM**. The line under the button says that the aircraft was
   written and reloaded, or what is wrong with it.
2. Click **<** at the top to return to the **Outliner**.
3. Click **Start**, press ``P``, then ``Enter``, and hold ``Space`` to take off.
   :doc:`first_steps` lists the keys.

.. image:: Images/own_aircraft_flight.jpg
   :alt: The Iris holding its height above the airbase
   :class: no-float-left

The built-in ArduPilot flies the aircraft with its own default gains. If the aircraft
shakes or drifts, check the mass, the inertia, and the motor positions first, and then
tune the gains as on a real aircraft. The parameters are in the ``firmwares`` folder of
the aircraft, in ``ardupilot_Vehicle1.param`` if the aircraft was created as
``Vehicle1``. PteroSim reads this file at each **Start**. Keep only one
``ardupilot_*.param`` there.

If **Start** does nothing, read the message at the lower right. The most common one
says that an engine turns a propeller nothing draws: that motor has no propeller mesh.

Fly it with your own autopilot
------------------------------

**ArduPilot** takes the same ``.param`` file, see :doc:`sitl_simulation_ardupilot`.

**PX4** needs an airframe file, and a new aircraft has none. Copy
``x500/firmwares/px4_x500`` into the ``firmwares`` folder of your aircraft, rename it
to ``px4_<name>``, and enter your motors in it. ``CA_ROTORn_PX`` is the position forward
and ``CA_ROTORn_PY`` the position to the right, both in metres; ``CA_ROTORn_CT`` is the
thrust at full throttle, in newtons. Then follow :doc:`sitl_simulation_px4`.

Start from a similar aircraft
-----------------------------

It is often faster to copy an aircraft than to start from an empty one. Place it from
the **+ Add** menu, right-click it in the **Outliner**, and choose **Duplicate**. The
copy has its own name and folder, so the original stays as it was.

- A plane: ``c172p`` or ``advanced_plane``.
- A VTOL: ``standard_vtol``, ``tiltrotor``, or ``quadtailsitter``.
- A hexacopter: ``typhoon_h480``.

To change the number of motors, add or remove them, and make the same change under
:doc:`Inputs <editor/inputs>`. Then set ``FRAME_CLASS`` and ``FRAME_TYPE`` in the
``.param`` file to `your frame
<https://ardupilot.org/copter/docs/frame-type-configuration.html>`_.

Move it to another computer
---------------------------

Everything about the aircraft is in one folder, ``PteroSim/PteroSimAircrafts/<name>``.
Copy the folder into the same place of another PteroSim, for example of a new release,
and the aircraft appears in the **Place** list.

.. |rarr| unicode:: U+2192
