Buoyancy
========

A gas cell is a volume of lifting gas that carries an airship or a balloon. Its
lift is the weight of the air it displaces less the weight of its own gas, so it
changes with altitude, pressure, and temperature.

Gas cells are written in the vehicle's main file, ``<Name>.xml``, in the JSBSim
element ``buoyant_forces``. **Apply to FDM** keeps that element as you wrote it.
Edit the file while the vehicle is not in the scene, then place the vehicle.

The envelope of ``ZLT-NT``, the Zeppelin NT that comes with PteroSim, is one cell
of helium. Without its ballonets and heat exchange it reads:

.. code-block:: xml

   <buoyant_forces>
     <gas_cell type="HELIUM">
       <location unit="M">
         <x> 34.15 </x>
         <y> 0.00 </y>
         <z> 0.00 </z>
       </location>
       <x_radius unit="M"> 40.50 </x_radius>
       <y_radius unit="M"> 7.05 </y_radius>
       <z_radius unit="M"> 7.05 </z_radius>
       <max_overpressure unit="PA"> 600.0 </max_overpressure>
       <valve_coefficient unit="M4*SEC/KG"> 0.0075 </valve_coefficient>
       <fullness> 0.95 </fullness>
     </gas_cell>
   </buoyant_forces>

Elements
--------

**type**
   The gas: ``HELIUM``, ``HYDROGEN``, or ``AIR``.

**location**
   Centre of the cell in the JSBSim structural frame: X aft, Y right, and Z up.
   The lift acts here, so a cell ahead of the centre of mass raises the nose. See
   **Coordinate systems** in :doc:`Build Your Own Vehicle <index>`.

**x_radius**, **y_radius**, **z_radius**
   Semi-axes of the cell, an ellipsoid. They set its volume and with it the
   lift.

**x_width**
   Length of a cylinder along X. It takes the place of ``x_radius``;
   ``y_radius`` and ``z_radius`` are then the radii of the cylinder.

**fullness**
   How full the cell is at sea level, above 0 and up to 1. A cell without this
   element, or with ``0``, is full. The gas expands with altitude, and a cell
   below 1 has room for it.

**max_overpressure**
   Pressure above the outside air at which the cell starts to let gas out.

**valve_coefficient**
   How fast the valve lets gas out when it is opened. The property
   ``valve_open`` of the cell opens it, from 0 to 1. A coefficient of ``0`` is a
   cell without a valve.

**ballonet**
   A bag of air inside the cell, written as an element of ``gas_cell`` with the
   same size and pressure elements. Pumping air into it keeps the envelope's
   pressure up and makes the airship heavier. ``ZLT-NT/ZLT-NT.xml`` shows how to
   write one, with its blower.

Read a cell in flight
---------------------

The first cell publishes its state under ``buoyant_forces/gas-cell[0]/``, such as
``buoyancy-lbs`` for the weight of the air it displaces, in pounds-force, with the
weight of the gas not taken off. A script reads it with
``aircraft.properties(["buoyant_forces/gas-cell[0]/buoyancy-lbs"])``, and
:doc:`Logic Graphs <logic_graphs>` can take it as an input.
