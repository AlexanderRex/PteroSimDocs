SITL simulation with Betaflight
===============================

Betaflight SITL is the Betaflight firmware built as a program for your computer.
PteroSim sends it the readings of the aircraft's sensors and your sticks, and
Betaflight drives the motors. The Betaflight App connects to it as it does to a
real flight controller.

In the video a script flies a SectorD5 in ACRO with the Betaflight App connected:

.. raw:: html

   <iframe style="width: 100%; aspect-ratio: 16 / 9; border: 0; margin-bottom: 24px"
           src="https://www.youtube-nocookie.com/embed/9g8lZ5UJjtA"
           title="Betaflight SITL in PteroSim with the Betaflight App connected" loading="lazy"
           allow="encrypted-media; picture-in-picture" allowfullscreen></iframe>

Betaflight runs in Ubuntu, under WSL2 or on a Linux computer. All commands on this
page run there, unless the text says otherwise.

Build Betaflight
----------------

Build it once:

.. code-block:: bash

   sudo apt install build-essential git
   git clone https://github.com/betaflight/betaflight.git
   cd betaflight
   make configs
   make CONFIG=SITL_REAL_FLIGHT

The program appears in the ``obj`` folder as
``betaflight_<version>_SITL_SITL_REAL_FLIGHT``.

This is Betaflight's development branch, ``master``. Release 2026.12 does not
connect to PteroSim. The steps below were run with the ``master`` of 1 January 2027.
If a later one does not build or connect, run ``git checkout 2ffb651``, delete the
``obj`` folder, and repeat the two ``make`` commands. Delete ``obj`` before every later
build too: the commands on this page expect one program there.

Set up the receiver and the switches
------------------------------------

Betaflight starts with another receiver and no switches assigned. In the ``betaflight``
folder save these lines as ``pterosim.txt``:

.. code-block:: text

   feature -RX_MSP
   feature RX_UDP
   aux 0 0 0 1700 2100 0 0
   aux 1 1 1 900 1500 0 0
   set telemetry_1_uart = UART4
   set telemetry_1_protocol = MAVLINK
   save

- The ``feature`` lines make Betaflight take the sticks from PteroSim.
- The ``aux`` lines put ARM on the arm switch, AUX1, and ANGLE on positions 1 to 3 of
  the mode switch, AUX2. In positions 4 to 6 Betaflight flies in ACRO.
- The ``telemetry`` lines send Betaflight's flight mode and arming state to the flight
  display.

Load the file:

.. code-block:: bash

   ./obj/betaflight_*_SITL_SITL_REAL_FLIGHT --config pterosim.txt

Betaflight prints ``Config file processed, EEPROM saved`` and exits. It keeps its
settings in ``eeprom.bin`` in the folder you start it from, so start it from the same
folder every time.

Fly one aircraft
----------------

1. **Start PteroSim** and place an ``F450`` while the simulation is stopped.

2. Set its **Control source** to **BetaFlight**:

   .. image:: Images/control_source_panel.png
      :alt: Details of the selected aircraft with the list of control sources
      :class: no-float-left

3. Set **Physics, Hz** to **500** in the bar at the top, then press **Start** beside it.
   At a lower rate the aircraft shakes. At 1000 the simulation can run slower than real
   time.

4. **Run Betaflight** from the folder with ``eeprom.bin``:

   .. code-block:: bash

      ./obj/betaflight_*_SITL_SITL_REAL_FLIGHT

   This is enough on Linux, and in WSL2 with ``networkingMode=mirrored`` in
   ``.wslconfig``. In WSL2 without it, give Betaflight the address of Windows:

   .. code-block:: bash

      ./obj/betaflight_*_SITL_SITL_REAL_FLIGHT \
        --ip $(ip route | awk '/default/ {print $3; exit}')

   Betaflight prints ``New connection on UART4`` when PteroSim has connected to it.
   ``Ctrl+C`` in its terminal stops it.

5. Wait five seconds for Betaflight to start, press ``P`` to take the controls, and press
   ``Enter`` once to raise the arm switch. About two seconds later **DISARMED** goes from
   the display. The propellers stand still until you raise the throttle.

6. Hold ``Space`` until the aircraft leaves the ground. The throttle lever stays where you
   leave it; the F450 hovers with the lever at about 54 %. Climb a few metres before you
   move the other sticks.

The keys and the gamepad are the same as under **Manual**, see :doc:`first_steps`, except
that ``R`` puts the aircraft back at the start disarmed: press ``Enter`` again. The
flight display shows Betaflight's own flight mode, and below it your arm switch, mode
switch and throttle lever. ``Tab`` steps through the views; this is the first-person one:

.. image:: Images/betaflight_angle.jpg
   :alt: First-person view of the F450 flown by Betaflight in ANGLE
   :class: no-float-left

Keys ``1`` to ``6`` set the mode switch, and ``M`` moves it to the next position. In
ANGLE Betaflight levels the aircraft when you let go of the sticks. In ACRO the sticks
set the rate of rotation and nothing levels it, so fly ACRO with a gamepad.

If it does not arm
~~~~~~~~~~~~~~~~~~

While it is disarmed, Betaflight prints every second what keeps it from arming, after
``Arming disabled:``.

- ``RXLOSS``, ``FAILSAFE``: Betaflight gets no sticks. This is normal until you first
  raise the arm switch: PteroSim sends nothing before that. If it stays afterwards, stop
  Betaflight, load ``pterosim.txt`` again, and start Betaflight from the same folder.
- ``BOOTGRACE``: wait. Betaflight does not arm in its first five seconds.
- ``THROTTLE``: lower the throttle lever with ``Left Ctrl``.
- ``ANGLE``: the aircraft is tilted. Press ``R`` to put it back at the start.
- ``ARM_SWITCH``, ``NOT_DISARMED``: the arm switch was raised while something else kept
  Betaflight from arming, or before you restarted Betaflight. Remove the other reasons
  first, then lower the switch and raise it again.

If Betaflight does not connect at all, see :doc:`troubleshooting`.

Connect the Betaflight App
--------------------------

Install the desktop `Betaflight App
<https://github.com/betaflight/betaflight-configurator/releases>`_ and start the
simulation and Betaflight before you connect it. The App in a browser cannot open this
connection by itself.

1. Click the gear at the bottom left and choose **Options**. Turn on **Enable Expert
   Mode**, then **Enable manual connection mode**.

2. Open the list beside the connect button and choose **Betaflight SITL**. This is
   ``tcp://127.0.0.1:5761``:

   .. image:: Images/betaflight_app_connect.png
      :alt: The list of the Betaflight App's connect button with the Betaflight SITL entry
      :class: no-float-left

**Setup** shows the attitude of the simulated aircraft and its GPS position, **Receiver**
your sticks, and **Modes** the two switches from ``pterosim.txt``. Once you have raised the
arm switch in PteroSim, the marks follow ``Enter`` and ``M``:

.. image:: Images/betaflight_app_modes.png
   :alt: Modes tab of the Betaflight App with ARM on AUX 1 and ANGLE on AUX 2
   :class: no-float-left

The aircraft arms and flies with the App connected. **Save** keeps your changes in
``eeprom.bin``. After **Save and Reboot** Betaflight exits: start it again with the command
that runs it and reconnect the App.

Connect QGroundControl
----------------------

Betaflight speaks MAVLink on one port, and that port takes one client. With the settings
above the client is PteroSim, which reads the flight mode there. To connect QGroundControl
instead, stop Betaflight and change one line in ``pterosim.txt``:

.. code-block:: text

   set telemetry_1_uart = UART2

Load the file again and start Betaflight. Then add a **Comm Link** of the type **TCP** in
QGroundControl, with the server address ``127.0.0.1`` and the port **5762**. Betaflight
sends its attitude, altitude, flight mode and stick channels there. The flight display of
PteroSim then shows only your own switches.

Fly from a script
-----------------

Betaflight takes the sticks as UDP packets on port 9004: the time in seconds as a double,
then sixteen channels from 1000 to 2000 in the order roll, pitch, throttle, yaw, AUX1,
AUX2 and on. This script takes off, flies forward, stops and lands. It reads the climb rate
through the :doc:`Python SDK <python_api>` and holds it with the throttle:

.. code-block:: python

   import socket
   import struct
   import time

   from pterosim import PteroSim

   INSTANCE = 0   # instance ID of the aircraft
   HOVER = 1535   # throttle that keeps an F450 at its height

   aircraft = PteroSim().get_aircraft(INSTANCE)
   radio = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
   CLIMB_RATE = "velocities/h-dot-fps"


   def send(seconds, arm, climb=None, pitch=1500):
       """Hold the sticks. climb is in m/s; None keeps the throttle down."""
       end = time.time() + seconds
       while time.time() < end:
           throttle = 1000
           if climb is not None:
               speed = aircraft.properties([CLIMB_RATE])[CLIMB_RATE] * 0.3048
               throttle = HOVER + int(60 * (climb - speed))
               throttle = max(1100, min(1900, throttle))
           channels = [1500, pitch, throttle, 1500, arm, 1000] + [1000] * 10
           packet = struct.pack("<d16H", time.time(), *channels)
           radio.sendto(packet, ("127.0.0.1", 9004 + 10 * INSTANCE))
           time.sleep(0.01)


   send(2, arm=1000)                       # arm switch down
   send(2, arm=2000)                       # arm switch up
   send(5, arm=2000, climb=1.5)
   send(3, arm=2000, climb=0, pitch=1600)  # fly forward
   send(3, arm=2000, climb=0, pitch=1400)  # stop
   send(12, arm=2000, climb=-0.7)          # land
   send(1, arm=1000)

Start the simulation and Betaflight, wait five seconds, and run the script. You can press
``P`` and watch, but do not raise the arm switch in PteroSim: from then until **Stop** it
sends your own sticks to the same port. If you have flown by hand, press **Stop** and
**Start** first.

The packets have to keep coming. When they stop in the air, Betaflight cuts the throttle
and disarms within two seconds. The script counts real seconds, so do not pause the
simulation while it runs.

The script sends to ``127.0.0.1``, which reaches Betaflight on Linux and in WSL2 with
``networkingMode=mirrored``. In WSL2 without it, run the script on Windows and replace the
address with the one that ``hostname -I`` prints in Ubuntu.

Several aircraft
----------------

Each aircraft gets its own Betaflight, started from a folder of its own with its own
``eeprom.bin``. ``--instance N`` connects a Betaflight to the aircraft with instance ID
``N``. In a scene with no other aircraft, the first one you place is instance 0, the next
one instance 1, and so on; ``aircraft_status()`` of the :doc:`python_api` shows the ID of
each.

Place the aircraft and set the **Control source** of each to **BetaFlight**. Stop the
Betaflight that still runs, and give each aircraft a copy of your settings, in the
``betaflight`` folder:

.. code-block:: bash

   mkdir aircraft0 aircraft1
   cp eeprom.bin aircraft0
   cp eeprom.bin aircraft1

Press **Start** and run each Betaflight in its own terminal, from the ``betaflight``
folder. In WSL2 without mirrored networking add the same ``--ip`` as for one aircraft:

.. code-block:: bash

   cd aircraft0 && ../obj/betaflight_*_SITL_SITL_REAL_FLIGHT --instance 0

.. code-block:: bash

   cd aircraft1 && ../obj/betaflight_*_SITL_SITL_REAL_FLIGHT --instance 1

``P`` takes the next aircraft each time you press it.

.. image:: Images/betaflight_two.jpg
   :alt: Two F450 in the air, each flown by its own Betaflight
   :class: no-float-left

.. list-table:: Ports of the first two aircraft
   :header-rows: 1

   * - Port
     - Instance 0
     - Instance 1
   * - Motors, UDP
     - 9001
     - 9011
   * - Sensors, UDP
     - 9003
     - 9013
   * - Sticks, UDP
     - 9004
     - 9014
   * - Betaflight App on UART1, TCP
     - 5761
     - 5771
   * - UART2, TCP
     - 5762
     - 5772
   * - PteroSim's flight display on UART4, TCP
     - 5764
     - 5774

Each further instance adds 10 to every port. More than one aircraft in a scene needs an
Edu or Pro license, see :doc:`licenses`.

Use another quadcopter
----------------------

The F450 and the SectorD5 are ready for Betaflight. Another quadcopter needs four more
lines in its ``Controls.xml``, one for each motor output of Betaflight: aft right, front
right, aft left, front left. Without them it connects, but the motors stand still or the
wrong ones turn.

Before you place the aircraft, open ``PteroSim/PteroSimAircrafts/<name>/Controls.xml`` in
the release folder and add the lines before ``</control_bindings>``. For the ``x500``:

.. code-block:: xml

   <binding stack="BetaFlight" channel="0" type="Motor" index="3" label="aft right"/>
   <binding stack="BetaFlight" channel="1" type="Motor" index="0" label="front right"/>
   <binding stack="BetaFlight" channel="2" type="Motor" index="1" label="aft left"/>
   <binding stack="BetaFlight" channel="3" type="Motor" index="2" label="front left"/>

- ``index`` is the number of the motor in the aircraft. The ``x500`` counts its motors as
  ArduPilot and PX4 do: 0 front right, 1 aft left, 2 front left, 3 aft right. Another
  aircraft may count them differently, as ``crazyflie_bl`` does: take the numbers from its
  own ``Motor`` lines.
- If those lines have an ``out`` attribute, copy it into the new ones.

The ``x500`` flies on Betaflight's default gains. A heavier or smaller aircraft may need
its own, which you set in the **PID Tuning** tab of the Betaflight App.
