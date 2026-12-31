Getting Started
===============

System requirements
-------------------

**Minimum:**

* OS: Windows 10 64-bit / Ubuntu 22.04
* CPU: Quad-core, 2.5 GHz
* RAM: 8 GB
* GPU: GTX 770 / RX 570
* Storage: 5 GB

**Recommended:**

* OS: Windows 11 / Ubuntu 24.04
* CPU: 6+ cores, 3.0+ GHz
* RAM: 16 GB
* GPU: RTX 2070+ / RX 5700+
* Storage: 10 GB SSD

PteroSim needs an internet connection while it runs: it checks the license, the
free one included.

Install PteroSim
----------------

1. Download the archive for your system from the `latest release
   <https://github.com/PteroLabsAI/PteroSim-UAV-Simulator/releases/latest>`_:
   ``.7z`` for Windows, ``.tar.xz`` for Linux.

2. Unpack it. Windows 11 opens a ``.7z`` by itself; on Windows 10 use
   `7-Zip <https://www.7-zip.org/>`_. On Linux:

   .. code-block:: bash

      VERSION=v0.6.0  # the release you downloaded
      mkdir PteroSim-$VERSION
      tar -xf PteroSim-$VERSION-Linux.tar.xz -C PteroSim-$VERSION

3. Start ``PteroSim.exe`` on Windows or ``./PteroSim.sh`` on Linux, and accept
   the license agreement. PteroSim then asks whether it may send crash reports
   and usage data.

You can now :doc:`fly by hand <first_steps>`. Nothing else has to be installed
for that. To update, unpack the new release into a new folder.

The rest of this documentation writes ``<release>`` for the folder you unpacked,
the one that holds ``PteroSim.exe`` or ``PteroSim.sh``.

Install the Python SDK
----------------------

The SDK comes with every release, in the version that release needs. It takes
`Python <https://www.python.org/downloads/>`_ 3.10 to 3.13. Install it from the
release folder, in a virtual environment:

.. code-block:: powershell

   # Windows PowerShell
   cd <release>
   python -m venv pterosim-venv
   .\pterosim-venv\Scripts\Activate.ps1
   python -m pip install .\PteroSim\Plugins\PteroSimScripting\SDK\python

.. code-block:: bash

   # Linux
   cd <release>
   python3 -m venv pterosim-venv
   source pterosim-venv/bin/activate
   python -m pip install ./PteroSim/Plugins/PteroSimScripting/SDK/python

If PowerShell refuses to run ``Activate.ps1``, allow scripts for your user with
``Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`` and activate again.

After an update of PteroSim, install the SDK again from the new release folder.

With PteroSim running, check the connection:

.. code-block:: python

   from pterosim import PteroSim

   sim = PteroSim()  # localhost:10010
   print([vehicle.name for vehicle in sim.list_aircraft_classes()])

It prints the vehicles of your release. :doc:`python_api` lists every call, and
`PteroSimScripts <https://github.com/PteroLabsAI/PteroSimScripts>`_ has complete
examples.

Autopilots and ground stations
------------------------------

To run an autopilot of your own, install what you need of these:

* `PX4 <https://docs.px4.io/main/en/dev_setup/dev_env_linux_ubuntu>`_, see
  :doc:`sitl_simulation_px4`
* `ArduPilot <https://ardupilot.org/dev/docs/building-setup-linux.html>`_, see
  :doc:`sitl_simulation_ardupilot`
* `QGroundControl <https://qgroundcontrol.com/>`_ or `Mission Planner
  <https://ardupilot.org/planner/docs/mission-planner-installation.html>`_
