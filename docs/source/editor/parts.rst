Parts
=====

Parts are the meshes that draw the vehicle. Each part is one ``.glb`` file with
a position, a rotation and a kind, which says what moves it. Parts are stored in
``Visual.xml`` and their files in the vehicle's ``meshes`` directory. They add no
mass and no aerodynamics; those are set under :doc:`mass_balance` and
:doc:`aerodynamics`.

Add a mesh
----------

1. Choose the kind above the **Drop a .glb here** area.
2. Drop one or more ``.glb`` files on the area.

.. image:: ../Images/editor_parts.png
   :alt: Parts section of the vehicle editor with one part open
   :class: no-float-left

PteroSim copies each file into the vehicle's ``meshes`` directory, so the
vehicle can be moved to another computer as one directory. Drop the same file
again to use it for another part: four propellers can share one mesh. A
different file with a name that is already in use is refused; rename it first.

A finished edit is saved to ``Visual.xml`` at once and the vehicle in the scene
follows it. **Ctrl+Z** takes the last edit back, until **Apply to FDM**.

Parts are listed by kind. Open a part to edit it and to place it in the scene
with the gizmo. The cross takes the part off the vehicle and leaves its
file in ``meshes``.

Kinds
-----

**Fixture**
   Fixed to the airframe or to the part it rides: a fuselage, an arm, a landing
   leg.

**Propeller**
   Spun by a motor. Its hub stands at that motor's **Location, m** under
   :doc:`propulsion`, and it turns at the motor's speed. The vehicle does not
   start while a motor that turns a propeller or a rotor has no such part.

**Surface**
   Hinged, and turned by a position the flight model reports: an elevator, an
   aileron, a flap.

**Nacelle**
   Hinged, and tilted together with the motor of the propeller that rides it,
   as on a tiltrotor.

Fields
------

**Position**
   Metres, X forward, Y right, Z up. For a fixture it is measured from the
   vehicle's centre of mass or from the part it rides, for a propeller from its
   motor, and for a surface or a nacelle from its own hinge.

**Rotation**
   Roll, pitch and yaw in degrees. It turns the mesh where it stands, for
   example when the model was exported facing another way.

**Axis**
   The line the part turns about; only its direction matters. The default is
   ``0 0 1`` for a propeller and ``0 1 0`` for a surface or a nacelle. A
   propeller turns about this line the way its motor turns, which
   :doc:`propulsion` sets with **Sense**.

**Motor**
   The label of the motor that spins a propeller. A new propeller takes the
   first motor, so choose the right one for each of the others.

**Hinge**
   The point a surface or a nacelle turns about, measured from the vehicle's
   centre of mass or from the part it rides.

**Gizmo holds**
   Selects what the gizmo moves: the mesh, or the hinge. On the hinge, the X
   arrow of the gizmo is the hinge line.

**Travel**
   The largest deflection drawn either way, in degrees. ``0`` sets no limit.

**Reports**
   The position that turns a surface. A new surface has none and stands still.
   The list offers ``elevator``, ``left-aileron``, ``right-aileron``, ``rudder``,
   ``flap``, ``speedbrake``, and ``spoilers``. For another property of the flight
   model, read in degrees, write its path as the ``source`` of the surface in
   ``Visual.xml``. Edit the file while the vehicle is not in the scene, then
   place the vehicle.

**Name**
   What other parts call this part in **Rides**. Renaming it updates them.

**Rides**
   The part this one is attached to and moves with. It is shown when the vehicle
   has a part that can carry this one.

Example: propellers of a quadcopter
-----------------------------------

1. Place the four motors under :doc:`propulsion`. Motors that turn opposite ways
   have opposite **Sense**.
2. Select **Propeller** and drop the propeller's ``.glb`` four times.
3. Open each propeller and choose its **Motor**. It moves to that motor.
4. If the mesh does not sit on the shaft, correct **Position**; if it lies on its
   side, correct **Rotation**.
