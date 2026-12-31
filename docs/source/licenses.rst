Licenses
========

PteroSim runs under a Free license until you enter a key.

.. list-table::
   :header-rows: 1
   :widths: 40 20 20 20

   * -
     - Free
     - Edu
     - Pro
   * - Aircraft in the scene
     - 1
     - 5
     - Unlimited
   * - Simulation time
     - 2 hours, then a 5-hour wait
     - Unlimited
     - Unlimited
   * - Wind and turbulence
     - No
     - Yes
     - Yes
   * - Time scale, and step mode faster than real time
     - No
     - No
     - Yes
   * - Commercial use
     - No
     - No
     - Yes

Everything else is the same under every license: all aircraft, vehicles of your
own, PX4, ArduPilot and Betaflight, the sensors, and the Python API. Prices are
on `pterolabs.ai <https://pterolabs.ai/#pricing>`_.

The two hours of the Free license count only while the simulation runs. After the
wait, start PteroSim again.

PteroSim checks the license online while it runs, the Free one too. If the
connection is lost for several minutes, the simulation stops, and PteroSim has
to be started again.

Enter a key
-----------

1. Click **Upgrade** beside the name of your license on the screen.
2. Paste the key and click **Activate**.

On one computer the key serves one running PteroSim at a time. Start a second
one, and the first goes on under the Free license.

To change or cancel the plan, click **Manage subscription**. With a Pro license
it is beside the name of the license, with an Edu license in the window that
**Upgrade** opens.

From Python
-----------

A script meets the same limits. ``set_wind`` and ``set_turbulence`` raise
``PERMISSION_DENIED`` without an Edu or Pro license, and ``spawn`` is refused
above the number of aircraft. ``set_time_scale`` needs a Pro license; without it
the simulation stays at 1.0, which ``status().time_scale`` shows. In step mode a
``step`` takes at least as long as the time it simulates, unless the license is
Pro.

When the two hours of the Free license are over, every call raises
``PERMISSION_DENIED``.
