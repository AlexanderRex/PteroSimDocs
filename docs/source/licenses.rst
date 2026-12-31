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
   * - Time scale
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

The two hours of the Free license count only while the simulation runs.

Enter a key
-----------

1. Click **Upgrade** beside the name of your license on the screen.
2. Paste the key and click **Activate**.

The key is checked online, now and at every start. To change or cancel the plan,
click **Manage subscription** in the same window.

From Python
-----------

A script meets the same limits. ``set_wind`` and ``set_turbulence`` raise
``PERMISSION_DENIED`` without an Edu or Pro license, and ``spawn`` is refused
above the number of aircraft. ``set_time_scale`` needs a Pro license; without it
the simulation stays at 1.0, which ``status().time_scale`` shows.
