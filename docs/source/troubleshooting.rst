Troubleshooting
===============

Read the log
------------

PteroSim writes its log to ``<release>/PteroSim/Saved/Logs/PteroSim.log``. It
says why an aircraft was refused, which port a flight stack is awaited on, and
what stopped a start. Search it for ``Error`` and ``Warning`` first.

PteroSim does not start
-----------------------

**"PteroSim requires an internet connection to start"**
   The license check found no connection. Connect and start PteroSim again.
   Behind a company firewall, allow PteroSim to make HTTPS connections.

**It exits at once without a window**
   A run with ``-RenderOffScreen``, ``-nullrhi`` or ``-unattended`` needs the
   license agreement accepted on the command line, see :doc:`headless`.

The aircraft does not take off by hand
--------------------------------------

- The display says **DISARMED**: press ``Enter``. If the motors stay off, it
  shows ArduPilot's reason.
- The keys move the camera instead of the aircraft: press ``P`` to take the
  controls.
- Nothing answers at all: check that **Control source** is **Manual** and that
  the simulation is started.

PX4, ArduPilot or Betaflight does not connect
---------------------------------------------

1. Check the aircraft's **Control source**, and that the simulation is started.

2. Check the port. The flight stack's instance number must be the aircraft's
   instance ID, which ``aircraft_status()`` reports. For the instance ID ``N``
   PteroSim listens on:

   .. list-table::
      :header-rows: 1

      * - Flight stack
        - Port
      * - PX4
        - ``4560 + N``, TCP
      * - ArduPilot
        - ``9002 + 10*N``, UDP
      * - Betaflight
        - ``9001 + 10*N``, UDP

3. Check the address. A flight stack in WSL reaches PteroSim on Windows at
   ``127.0.0.1`` with ``networkingMode=mirrored`` in ``.wslconfig``, and at the
   address of the default gateway without it:

   .. code-block:: bash

      ip route | awk '/default/ {print $3; exit}'

4. Allow PteroSim through the Windows firewall for the port above.

5. Close what is left of an earlier run. A flight stack still running holds its
   ports, and its instance number.

A script does not connect
-------------------------

``PteroSim()`` connects to ``localhost:10010``. Check that PteroSim is running
and that no second copy of it holds the port.

The port is open only to the computer PteroSim runs on. WSL reaches it with
``networkingMode=mirrored`` in ``.wslconfig``. From another computer, forward it
over SSH and connect to ``localhost`` as before:

.. code-block:: bash

   ssh -L 10010:127.0.0.1:10010 <user>@<PteroSim computer>

If a call is missing or takes other arguments than :doc:`python_api` says,
the SDK comes from another release. Install the one in your release folder, see
:doc:`getting_started`.

The camera returns no frames
----------------------------

With ``-nullrhi`` PteroSim draws nothing, cameras included. Use
``-RenderOffScreen``, see :doc:`headless`.

The simulation is slower than real time
---------------------------------------

- Lower **Quality** and **Render scale** under **Menu** |rarr| **Settings**
  |rarr| **Graphics**.
- Lower **Physics, Hz** in the bar at the top, unless your flight stack needs
  the rate you set.
- Close other programs that use the graphics card.

Get help
--------

Write to `the issue tracker
<https://github.com/PteroLabsAI/PteroSim-UAV-Simulator/issues>`_ and attach
``PteroSim.log``, the version you run, and your operating system.

.. |rarr| unicode:: U+2192
