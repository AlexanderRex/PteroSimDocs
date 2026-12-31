External Forces
===============

An external force is a force or a moment applied from outside the
flight-dynamics model: a tow, a tether, a tug, or a thruster calculated
elsewhere. It acts on the vehicle as one rigid body and is not attached to a
visual part.

External forces are written in the vehicle's main file, ``<Name>.xml``, in the
JSBSim element ``external_reactions``. **Apply to FDM** keeps that element as you
wrote it. Edit the file while the vehicle is not in the scene, then place the
vehicle.

.. code-block:: xml

   <external_reactions>
     <force name="tow" frame="BODY">
       <location unit="M">
         <x> 0.20 </x>
         <y> 0.00 </y>
         <z> -0.05 </z>
       </location>
       <direction>
         <x> 1.0 </x>
         <y> 0.0 </y>
         <z> 0.0 </z>
       </direction>
     </force>
   </external_reactions>

Elements
--------

**force** or **moment**
   A force changes linear and angular motion according to its point of
   application. A moment changes angular motion only and takes no
   ``location``.

**name**
   Names the reaction and its properties, so it must be unique. A force
   publishes its magnitude as ``external_reactions/<name>/magnitude`` in
   pounds-force, its direction as ``/x``, ``/y``, and ``/z``, and its location as
   ``/location-x-in``, ``/location-y-in``, and ``/location-z-in``. A moment uses
   ``external_reactions/<name>/magnitude-lbsft`` in pound-feet and publishes its
   direction as ``/l``, ``/m``, and ``/n``.

**frame**
   Coordinate frame of ``direction``:

   * **BODY** rotates with the vehicle. Its axes are X forward, Y right, and Z
     down.
   * **LOCAL** is the local horizontal NED frame: north, east, and down.
   * **WIND** follows the current aerodynamic wind axes.
   * **INERTIAL** uses the inertial frame.

**location**
   Point where a force acts, in the JSBSim structural frame: X aft, Y right, and
   Z up. It is measured from the structural origin, not from the current centre
   of mass. The offset between this point and the centre of mass determines the
   moment produced by the force. The frame of ``direction`` does not change it:
   a BODY direction uses Z down while the location uses Z up. See **Coordinate
   systems** in :doc:`Build Your Own Vehicle <index>`.

**direction**
   Direction vector in ``frame``. JSBSim normalizes it once, when the model is
   loaded, so only the ratio between its components matters. If the force's
   ``/x``, ``/y``, or ``/z`` properties change during a run, JSBSim does not
   normalize the new vector; its length then also scales the applied force.

Set the magnitude
-----------------

The magnitude is zero until something writes it. Use one of these:

* Add a binding in :doc:`Inputs <inputs>` and enter the magnitude property as
  its destination. The selected autopilot channel, or an SDK control supplied
  through ``set_controls``, then drives the property.
  ``aircraft.properties([...])`` reads it back.
* Publish the magnitude property from a block in :doc:`Logic Graphs
  <logic_graphs>`.
* Put a ``function`` inside the force or moment. JSBSim then takes the magnitude
  from the function and creates no magnitude property to write to. Orca's
  anti-torque jet is such a force: ``notar_jet`` in ``orca/orca.xml`` acts at the
  end of the tail boom along positive Y and reads
  ``fcs/notar/jet-force-lbs``.
