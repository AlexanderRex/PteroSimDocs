SITL simulation with PX4
========================


PX4 runs in WSL2 or on Linux and connects to PteroSim over TCP. Build it once, as
the `PX4 guide <https://docs.px4.io/main/en/dev_setup/building_px4.html>`_
describes:

.. code-block:: bash

   git clone https://github.com/PX4/PX4-Autopilot.git --recursive
   cd PX4-Autopilot
   make px4_sitl

Fly one aircraft
----------------

1. **Start PteroSim** and place an ``x500`` while the simulation is stopped.

2. Set its **Control source** to **PX4**, then press **Start**. PX4 may be started
   before or after the simulation.

   .. image:: Images/control_source_panel.png
      :alt: Details of the selected aircraft with the list of control sources
      :class: no-float-left

3. Give PX4 the parameters of the aircraft. They are in its folder, in
   ``firmwares/px4_<name>``. Copy the file into the PX4 build once, under a number
   that no other file there has:

   .. code-block:: bash

      cp <release>/PteroSim/PteroSimAircrafts/x500/firmwares/px4_x500 \
        build/px4_sitl_default/etc/init.d-posix/airframes/22100_pterosim_x500

   In WSL, ``<release>`` is a path under ``/mnt/c``.

4. **Run PX4** from the ``PX4-Autopilot`` folder:

   .. code-block:: bash

      PX4_SIM_MODEL=pterosim_x500 ./build/px4_sitl_default/bin/px4

   This is enough on Linux, and in WSL2 with ``networkingMode=mirrored`` in
   ``.wslconfig``. In WSL2 without it, first set the address of Windows:

   .. code-block:: bash

      export PX4_SIM_HOSTNAME=$(ip route | awk '/default/ {print $3; exit}')

   PX4 prints ``Simulator connected on TCP port 4560`` when it has found the
   aircraft.

Several aircraft
----------------

Each aircraft gets its own PX4. ``-i N`` connects a PX4 to the aircraft with
instance ID ``N``. In a scene with no other aircraft, the first one you place is
instance 0, the next one instance 1, and so on; ``aircraft_status()`` of the
:doc:`python_api` shows the ID of each. Start every PX4 in its own terminal:

.. code-block:: bash

   PX4_SIM_MODEL=pterosim_x500 ./build/px4_sitl_default/bin/px4 -i 0
   PX4_SIM_MODEL=pterosim_x500 ./build/px4_sitl_default/bin/px4 -i 1

For another type of aircraft copy its file under a number of its own and name it
in ``PX4_SIM_MODEL``.

.. list-table:: Ports and IDs of the first two aircraft
   :header-rows: 1

   * - Instance ID
     - Simulator, TCP
     - Ground station, UDP
     - Offboard API, UDP
     - MAVLink system ID
   * - 0
     - 4560
     - 18570, sends to 14550
     - 14580, sends to 14540
     - 1
   * - 1
     - 4561
     - 18571, sends to 14550
     - 14581, sends to 14541
     - 2

More than one aircraft in a scene needs an Edu or Pro license, see
:doc:`licenses`.

Plan a mission in QGroundControl
--------------------------------

1. Launch **QGroundControl** and open **Application Settings**:

   .. image:: Images/qgc_main_menu.png
      :alt: QGroundControl main menu and Application Settings
      :align: left

2. Add or edit a **Comm Link** to your PX4 instance (UDP to the **WSL IP** where SITL runs — ``hostname -I`` in Ubuntu — typically port **14550**):

   .. image:: Images/qgc_comm_link.png
      :alt: QGroundControl communication link configuration
      :align: left

   .. image:: Images/qgc_comm_link_edit.png
      :alt: QGroundControl comm link edit window with server address
      :align: left

3. Manually connect using the configured link:

   .. image:: Images/qgc_connect_link.png
      :alt: QGroundControl select link to connect
      :align: left

4. Head to **Plan Flight**:

   .. image:: Images/qgc_plan_flight.png
      :alt: QGroundControl main screen with Plan Flight highlighted
      :align: left

5. Create flight plan using options on the panel on the left of the screen and press the **Upload** button to upload the plan.

   .. image:: Images/qgc_plan_upload.png
      :alt: QGroundControl plan editor and Upload button
      :align: left

6. Exit planning mode and use the takeoff slider.

   .. image:: Images/qgc_takeoff_slider.png
      :alt: QGroundControl takeoff slider prompt
      :align: left
