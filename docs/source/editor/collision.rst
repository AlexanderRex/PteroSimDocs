Collision
=========

PteroSim builds the shape a vehicle collides with from its meshes: the
:doc:`Parts <parts>` of ``Visual.xml``. There is nothing to draw or to enter. A
part added, moved, or replaced changes the shape at the next **Start**.

The shape has three kinds of pieces:

- **Airframe hulls** follow the fixtures. A hull is convex, so a hollow or bent
  body is covered by several.
- **Moving hulls** follow the parts that turn, such as surfaces and nacelles.
  They move with their part in flight.
- **Blades** sweep the disc of every propeller and rotor.

The contacts under :doc:`Gear <gear>` carry the vehicle on the ground.

The first **Start** of a new or changed vehicle takes longer while its hulls are
made. They are kept for the next one.

Check the shape
---------------

1. Place the vehicle and click **Start**.
2. Open the vehicle in the **Outliner** and select **Collision** in its tree. The
   section shows the number of hulls and blades, and the widest gap between the
   hulls and the meshes in centimetres. Before the first **Start** it shows
   **Made at Start**.
3. Go back to the **Outliner**, select the vehicle, and turn on **Show debug
   draw** to see the shape as wires: orange for the airframe, magenta for the
   moving parts, and light blue for the blades. The switch draws every part of
   the vehicle; **Draw this part** in a part's section leaves that part out.

What a collision does
---------------------

- The hulls rest on what they touch, slide along it, or bounce off it. A hit
  faster than 3 m/s is a crash.
- A turning propeller or rotor that hits something is a crash.
- Two aircraft that hit each other too fast both crash.

``aircraft_status()`` of the :doc:`../python_api` reports the reason of a crash:
a hard landing, a hull impact, a rotor strike, a mid-air collision, or water.
