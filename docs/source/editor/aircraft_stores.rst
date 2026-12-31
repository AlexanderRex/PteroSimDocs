Aircraft Stores
===============

Aircraft Stores covers equipment carried outside the flight-dynamics model:
gimbals that aim cameras or sensors, grippers that carry payloads, ropes and
winches that hang lines from the vehicle, net guns, and parachutes. They are
stored in ``Payloads.xml`` and use the same vehicle frame as ``Visual.xml``:
X forward, Y right, and Z up. A component attached to a gimbal uses the
selected gimbal stage as its parent frame.

Gimbal
------

A gimbal is an invisible three-axis mount. Its mount has a fixed pose on the
vehicle; its head turns from that pose in yaw, roll, then pitch. A fixture or
gripper can ride the head or an individual gimbal stage, and so can a rope,
winch, net gun, or parachute. Another gimbal and a sensor that provides a
**Rides** setting can ride the head only. A propeller cannot ride a gimbal. A
vehicle may contain more than one gimbal.

.. image:: ../Images/editor_aircraft_stores_gimbal.png
   :alt: Gimbal section of the vehicle editor
   :class: no-float-left

**Name**
   The unique name shown in the aircraft tree and written to
   ``Payloads.xml``. Other components use this name in their **Rides** or
   parent setting.
   Renaming the gimbal updates those references. The name cannot be empty or
   duplicate the name of another visual part, gimbal, or gripper. It cannot
   contain a period because a period separates a gimbal name from a stage
   name, as in ``gimbal_1.yaw``.

**Mount (m)**
   Position of the fixed mount as X, Y, and Z in metres. When the gimbal rides
   the airframe, the position is measured from the vehicle centre of mass.
   When it rides another gimbal, it is measured from that gimbal's moving
   head.

**Direction (deg)**
   Resting orientation of the mount as roll, pitch, and yaw in degrees. Aim
   commands are offsets from this orientation; they do not replace it.

**Aimed by**
   Selects which source owns the target angles:

   * **MAVLink** uses the gimbal roll, pitch, and yaw bindings configured under
     **Inputs**. Each received actuator frame rewrites all three target axes;
     an unbound axis is held at zero. These bindings work only when the vehicle
     has exactly one gimbal. With two or more gimbals, PteroSim cannot decide
     which mount they address and disables the gimbal bindings.
   * **API** lets scripts set the target angles. Incoming actuator frames leave
     this gimbal unchanged.

   The selected source is saved with the vehicle. A script can take or return
   control temporarily without changing the saved value.

**Slew (deg/s)**
   Maximum roll, pitch, and yaw speed in degrees per simulated second. Each
   axis is limited separately. Zero removes the speed limit for that axis, so
   it moves as quickly as **Lag** permits. Negative values are rejected.

   These values describe the simulated servos. Autopilot gimbal-rate settings
   do not replace them.

**Lag (s)**
   First-order time constant applied while the head approaches its target.
   A larger value produces a slower, smoother response. Zero reaches the
   target within the current simulation step, subject to **Slew**. Negative
   values are rejected. PteroSim applies lag first and then the slew limit.

**Stops**
   Limits the head to the angles set in **Stops from (deg)** and **Stops to
   (deg)**. Without stops, the head turns as far as it is aimed. Ticking the
   box fills in roll -30 to 30, pitch -90 to 25, and yaw -180 to 180 degrees,
   the servo gimbal setup in ArduPilot's camera gimbal documentation.

**Stops from (deg)** and **Stops to (deg)**
   The lower and upper stop of each axis as roll, pitch, and yaw in degrees,
   measured from **Direction**. An aim past a stop holds the head at that stop,
   whether the aim comes from MAVLink or a script. An axis whose two stops are
   both 0 is locked at **Direction**. The stops must include the resting pose:
   a **Stops from** value above 0 or a **Stops to** value below 0 is rejected.
   The rows accept values only while **Stops** is ticked.

   The stops correspond to ArduPilot's ``MNT1_ROLL_MIN``, ``MNT1_ROLL_MAX``,
   ``MNT1_PITCH_MIN``, ``MNT1_PITCH_MAX``, ``MNT1_YAW_MIN``, and
   ``MNT1_YAW_MAX``. PteroSim does not change those parameters; set them to
   the same angles so that the autopilot and the simulated mount agree.

**Rides**
   Appears when another gimbal is available. **airframe** attaches this mount
   to the vehicle; selecting another gimbal attaches it to that gimbal's head.
   A gimbal cannot ride itself or form a circular chain. Changing **Rides**
   keeps the numeric **Mount** and **Direction** values and reinterprets them
   in the new parent frame.

Stopping the simulation returns the target and current gimbal angles to zero,
which places the head back at **Direction**.

Scripts aim a gimbal with ``set_gimbal`` and change its stops with
``set_gimbal_travel``; see the :doc:`../python_api`. A script does not write
the stops to the vehicle's files, but the panel shows them and saves them
with its next edit.

Gripper
-------

The gripper opens and closes around payload actors. Closing it takes the
nearest detached payload within **Reach**; opening it releases the held
payload. While held, the payload keeps the pose it had relative to the gripper
when taken. Its mass and centre of mass are represented in JSBSim by a point
mass. A vehicle can carry several grippers; each Gripper binding names the
gripper it works.

.. image:: ../Images/editor_aircraft_stores_gripper.png
   :alt: Gripper section of the vehicle editor
   :class: no-float-left

**Name**
   The unique name shown in the aircraft tree and written to
   ``Payloads.xml``. The name cannot be empty or duplicate another part name.
   Other components cannot ride a gripper, so renaming it does not update
   parent references.

**Mount (m)**
   Centre of the **Reach** sphere, as X, Y, and Z in metres. On the airframe it
   is measured from the vehicle centre of mass. When the gripper rides a
   gimbal or one of its stages, it is measured in that parent frame. A payload
   is not moved to this point when taken; it keeps its current pose relative
   to the gripper.

   When the FDM loads, PteroSim creates a zero-mass JSBSim point mass at the
   gripper's fitted vehicle position. Closing on a payload changes that point
   mass to the payload's mass and moves it to the payload's centre of mass.
   Releasing the payload returns the point mass to zero mass.

**Direction (deg)**
   Stored roll, pitch, and yaw values. They currently do not affect the
   gripper: **Reach** is a sphere, and a held payload keeps the pose it had
   relative to the gripper when taken.

**Reach (m)**
   Radius around **Mount** searched when the open gripper closes. PteroSim
   selects the nearest detached payload whose physics body overlaps this
   sphere. A gripper that closes empty stays closed and does not take a payload
   that enters the sphere later; it must open and close again. Reach must be
   greater than zero.

**Rides**
   Appears when the vehicle has a gimbal, a rope, or a winch. **airframe**
   attaches the gripper to the vehicle. Other choices attach it to a gimbal's
   head, an individual yaw or roll stage, or the free end of a rope or winch.
   Changing the parent keeps the numeric **Mount** and **Direction** values and
   reinterprets them in the new parent frame.

A gripper on a rope or winch hangs at the line's free end, and only one
gripper can ride each line. During a run its **Reach** is centred on the end
of the line. A payload it takes is towed by the line, and the vehicle feels
it through the line's pull.

Control a gripper through a **Gripper** binding under **Inputs**; the
**Destination** list offers each gripper by name. The binding reads the raw
actuator-frame value: above ``0.5`` closes the jaw, below ``-0.5`` opens it,
and values between the thresholds keep the current state. Commands act only
while the simulation is running. Configure the incoming channel so it can
produce both positive and negative commands. The simulation refuses to start
when a Gripper binding names a gripper the vehicle does not have, or when two
bindings name the same gripper.

Closing takes a payload only during the transition from open to closed.
Opening releases it. Stopping the simulation also opens the gripper, releases
any payload, and removes its mass from the aircraft.

Rope
----

A rope is a flexible line anchored at its mount on the airframe or on a
gimbal. During a run it has mass, stretches under load, drags in the air and
the wind, lies on the ground and on objects in the scene, and bends over their
edges against friction. It pulls on the vehicle at its mount and pushes other
aircraft and props that it touches. A gripper can ride its free end.

Add a rope with **+ Add** |rarr| **Rope** in the aircraft tree. The new rope,
``rope_1`` (the first free number), is 3 m of 2 mm cord anchored 0.1 m below
the centre of mass. To remove a rope, select it in the tree and press
**Delete**; a gripper on its end is removed with it. Ropes, winches, net guns,
and parachutes cannot be added or removed while the simulation is running.

Selecting a rope, winch, net gun, or parachute opens the **Rope** section. Its
first rows are the same for all four:

.. image:: ../Images/editor_aircraft_stores_rope.png
   :alt: Rope section of the vehicle editor
   :class: no-float-left

**Name**
   The name shown in the aircraft tree and written to ``Payloads.xml``. A
   gripper on the line's end and a Winch, Net gun, or Parachute binding refer to
   the line by this name. The panel shows the name but cannot change it.

**Mount (m)**
   Where the line is anchored, as X, Y, and Z in metres. On the airframe it is
   measured from the vehicle centre of mass; on a gimbal, in the frame of the
   selected gimbal stage. For a net gun this point is the muzzle, and for a
   parachute it is where the canopy is packed.

**Direction (deg)**
   Appears for a net gun and a parachute only. Roll, pitch, and yaw in degrees
   that set the X axis along which the net is shot or the canopy is thrown.

**Rides**
   Appears when the vehicle has a gimbal. **airframe** attaches the line to the
   vehicle. Other choices attach it to a gimbal's head or an individual yaw or
   roll stage. Changing the parent keeps the numeric **Mount** and
   **Direction** values and reinterprets them in the new parent frame. A rope
   or winch on a gimbal is anchored where the gimbal holds its mount when the
   simulation starts. A net gun or parachute on a gimbal launches from where
   the gimbal holds it at that moment, along the direction the gimbal points
   it.

The remaining rows are the line's numbers, each labelled with its attribute
name in ``Payloads.xml``. The file has no defaults: every number except
``bending_nm2`` must be stated. Every number must be greater than zero, except
``damping_s`` and ``bending_nm2``, which may be zero. The panel rejects a value
that the file would reject and shows the reason. A rope has these numbers:

**length_m**
   Length of the line in metres. Before the run, the line is drawn straight
   below its mount at this length. When the simulation starts, it hangs
   straight down from the mount.

**diameter_m**
   Thickness of the line in metres. It sets the line's cross-section for
   stretching, its air drag, its contact with surfaces, and how thick it is
   drawn.

**linear_density_kg_m**
   Mass of the line per metre of length, in kilograms per metre.

**modulus_gpa**
   Young's modulus of the line material in gigapascals. Together with
   ``diameter_m``, it sets how much the line stretches under load, as for a
   solid round line of that diameter.

**damping_s**
   Damping time of the line's stretching, in seconds. Zero is accepted.

**break_force_n**
   Tension in newtons at which the line breaks. A broken line stays broken
   until the simulation is stopped.

**bending_nm2**
   Bending stiffness of the line (EI) in newton square metres. At zero, the
   line folds freely, as a rope does. Above zero, it resists bending and can
   push along its length, as a rod does. A file without this number reads it
   as zero.

A line that crosses the disc swept by turning propeller or rotor blades stops
that engine, whether the line belongs to the same vehicle or to another one.
This applies to ropes, winch lines, nets, and parachute lines. PteroSim sets
JSBSim's ``propulsion/engine[N]/cut``: the engine makes no power and its
blades stop turning.

Stopping the simulation resets every line: a shot net and a deployed
parachute disappear, and ropes and winches are drawn at rest below their
mounts again. When the simulation starts again, each rope and winch hangs
whole from its mount at its ``length_m``, each net gun is loaded, and each
parachute is packed.

Scripts read a rope's current length and tension, and whether it has broken,
with ``list_ropes`` and ``rope``. They read and change its numbers with
``rope_params`` and ``set_rope_params``; see the :doc:`../python_api`. A script
can change the numbers only before the simulation starts. It does not write
them to the vehicle's files, and a number edited in the panel puts the file's
numbers back.

Winch
-----

A winch is a rope wound on a powered drum. It pays line out and reels it in at
up to ``max_speed_m_s``, holds up to ``max_length_m`` of line, and its clutch
slips at ``max_tension_n``. The line behaves as a rope does, and a gripper can
ride its free end.

Add a winch with **+ Add** |rarr| **Winch**. The new winch, ``winch_1``, starts
with 3 m of 2 mm cord paid out from a 10 m drum, reels at 1 m/s, and slips at
20 N. A winch has the rope's rows and numbers, with ``length_m`` read as
described below, and three numbers of its own:

**length_m**
   Line paid out when the simulation starts, in metres. It cannot exceed
   ``max_length_m``.

**max_length_m**
   Line the drum holds, in metres. The drum stops paying out when all of it is
   out. Reeling in stops when 0.05 m of line is left out.

**max_speed_m_s**
   Reel speed at full command, in metres per second.

**max_tension_n**
   Pull in newtons at which the clutch slips. While the line pulls this hard,
   the drum lets line out instead of pulling harder, and it reels in no faster
   than the line follows. With all of its line out, the drum stops, and the
   line carries the load up to ``break_force_n``.

Drive a winch with a **Winch** binding. The **Destination** list under
**Inputs** does not offer winches; add the binding to the vehicle's
``Payloads.xml`` and name the winch with ``winch=``:

.. code-block:: xml

   <binding channel="8" type="Winch" winch="winch_1" in="-1 1" out="-1 1"/>

After the **In, raw** and **Out, applied** mapping, the value is the reel
command: -1 reels in at ``max_speed_m_s``, 1 pays out at that speed, 0 holds
the drum, and values between scale the speed. Values beyond -1 and 1 are
limited to them. A command holds until the next actuator frame changes it.
Under **Inputs** the binding appears as **Winch winch_1**, and its **Live**
column shows the current line length in metres. The simulation refuses to
start when a Winch binding names a winch the vehicle does not have, or when two
bindings name the same winch.

With ArduPilot, PteroSim reads a winch channel the way ArduPilot drives a PWM
winch: with the binding's ranges at -1 to 1, 1500 µs holds the drum, 2000 µs
pays out at full speed, and 1000 µs reels in at full speed. A relaxed winch,
for which ArduPilot sends no pulse, holds its drum. With PX4, the binding reads
the actuator value PX4 sends on that channel unchanged.

Scripts drive a winch with ``set_winch``, by a rate from -1 to 1 or by a
target length, and read its length, tension, speed, and whether its clutch is
slipping with ``rope``; see the :doc:`../python_api`. ``set_winch`` is refused
for a winch that a Winch binding names, and after the winch's line has broken.

Net gun
-------

A net gun holds a square net packed at its muzzle and shoots it along its X
axis. A weight on each of the net's four corners is thrown forward and
outward, ``spread_deg`` off the axis, and pulls the net open as it flies. The
gun pushes back on the vehicle with the momentum of the weights. In flight the
net drags in the air and the wind, lies on the ground and on objects, wraps
around aircraft and props that it meets, and tears where its threads break. A
net that crosses a turning rotor stops that engine, as described under Rope.

Add a net gun with **+ Add** |rarr| **Net gun**. The new net gun,
``net_gun_1``, sits 0.12 m ahead of and 0.056 m above the centre of mass with a
pitch of 25 degrees. It shoots a 3 m net of 0.2 m meshes of 2 mm cord, with
0.025 kg weights thrown at 20 m/s and 20 degrees of spread. A net gun has these
numbers:

**side_m**
   Side of the square net in metres. It must be a whole number of
   ``mesh_m``.

**mesh_m**
   Width of one square mesh in metres. Each corner weight hangs on a cord of
   this length.

**diameter_m**, **linear_density_kg_m**, **modulus_gpa**, **damping_s**, and **break_force_n**
   Describe one thread of the net, with the same meaning as for a rope. The net
   weighs as much as all of its thread.

**corner_kg**
   Mass of each corner weight in kilograms.

**speed_m_s**
   Speed at which each weight is thrown, in metres per second, added to the
   muzzle's own velocity.

**spread_deg**
   Angle between each weight's throw and the gun's X axis, in degrees. It must
   be less than 90.

**friction**
   Friction coefficient between the net's threads where they cross and slide
   over each other.

Fire a net gun with a **NetGun** binding. The **Destination** list does not
offer net guns; add the binding to the vehicle's ``Payloads.xml`` and name the
gun with ``net_gun=``:

.. code-block:: xml

   <binding channel="10" type="NetGun" net_gun="net_gun_1" in="-1 1"/>

The gun fires the first time the mapped value rises above the middle of the
**Out, applied** range. The simulation refuses to start when a NetGun binding
names a net gun the vehicle does not have, or when two bindings name the same
one.

Scripts fire it with ``fire_net``; see the :doc:`../python_api`. The call is
refused before the simulation starts, in step mode, and once the gun has fired.
A gun fires once per run; stopping the simulation removes the net and loads the
gun again.

On a gimbal, the gun shoots where the gimbal points it when it fires. Aim the
gimbal through its bindings or with ``set_gimbal``, then fire.

Parachute
---------

A parachute holds a canopy packed at its mount. When it deploys, the canopy is
thrown along the parachute's X axis at ``speed_m_s`` and pulls its line out
behind it. Once the line is stretched, the canopy opens as it moves through
the air: its drag area grows with the distance it travels relative to the
wind and is full after ``fill_constant`` canopy diameters. The open canopy
drags at the end of the line, and the vehicle feels it through the line's
pull. The vehicle also takes the recoil of the throw. If the line breaks, the
canopy collapses and no longer drags. The canopy is drawn as a dome with its
suspension lines, open as far as it has filled.

Add a parachute with **+ Add** |rarr| **Parachute**. The new parachute,
``parachute_1``, is packed 0.06 m above the centre of mass with a pitch of 90
degrees. It throws a 1.2 m, 0.1 kg canopy upward at 5 m/s on 2 m of 2 mm cord,
with a drag coefficient of 0.8 and a fill constant of 8. A parachute has these
numbers:

**length_m**
   Length of the line between the mount and the canopy, in metres.

**diameter_m**, **linear_density_kg_m**, **modulus_gpa**, **damping_s**, and **break_force_n**
   Describe the line, with the same meaning as for a rope.

**canopy_kg**
   Mass of the canopy in kilograms, carried at the end of the line.

**canopy_diameter_m**
   Nominal diameter of the canopy in metres. The canopy's reference area is a
   disc of this diameter.

**drag_coefficient**
   Drag coefficient of the open canopy, referred to that disc.

**fill_constant**
   Distance the canopy travels through the air while it opens, in canopy
   diameters. At a steady speed, the canopy opens in ``fill_constant`` times
   ``canopy_diameter_m`` divided by that speed.

**speed_m_s**
   Speed at which the canopy is thrown along the parachute's X axis, in metres
   per second, added to the mount's own velocity.

Deploy a parachute with a **Parachute** binding. The **Destination** list does
not offer parachutes; add the binding to the vehicle's ``Payloads.xml`` and
name the parachute with ``parachute=``:

.. code-block:: xml

   <binding stack="PX4" channel="9" type="Parachute" parachute="parachute_1" in="-1 1"/>
   <binding stack="ArduPilot" channel="9" type="Parachute" parachute="parachute_1" in="-0.8 -0.4"/>

The parachute deploys the first time the mapped value rises above the middle
of the **Out, applied** range, and it deploys once per run. Under **Inputs**
the binding appears as **Parachute parachute_1**. Its **Live** column shows the
low end of the **Out, applied** range while the parachute is packed and the
high end once it has deployed. The simulation refuses to start when a
Parachute binding names a parachute the vehicle does not have, or when two
bindings name the same parachute.

PX4 sends -1 on its parachute channel and 1 to deploy, and the first binding
reads those values unchanged. ArduPilot moves its parachute servo from
``CHUTE_SERVO_OFF`` to ``CHUTE_SERVO_ON``, and PteroSim reads a servo pulse as
(PWM - 1500) / 500. The second binding names the defaults, 1100 µs and
1300 µs, as -0.8 and -0.4, so it deploys the parachute when the channel passes
1200 µs. For other settings, put both values on the same scale in ``in``,
the lower one first. When ``CHUTE_SERVO_ON`` is below ``CHUTE_SERVO_OFF``, also
set ``invert="1"``. While ArduPilot sends no pulse, as it does while it starts,
the parachute stays packed.

Scripts deploy a parachute with ``deploy_parachute``; see the
:doc:`../python_api`. The call is refused before the simulation starts, in
step mode, and once the parachute has deployed. Stopping the simulation packs
it again.

Payload mass
------------

A payload mass is a weight at a point of the vehicle: a battery pack, a camera,
or cargo that has no part of its own. It moves the centre of mass and changes
the inertia. It has no mesh.

Add one with **+ Add** |rarr| **Mass** in the aircraft tree. The new mass weighs
0.1 kg.

.. image:: ../Images/editor_aircraft_stores_mass.png
   :alt: Payload mass section of the vehicle editor
   :class: no-float-left

**Name**
   The name shown in the aircraft tree and written to ``Payloads.xml``. No two
   payload masses can share it.

**Where, m**
   Position as X, Y, and Z in metres, measured from the centre of mass of the
   vehicle without payloads.

**Mass, kg**
   Mass in kilograms. It must be greater than zero.

**Apply to FDM** adds the mass to the vehicle.

.. |rarr| unicode:: U+2192
