.. meta::
   :description: Check the ROCgdb system requirements and install ROCgdb on Linux
   :keywords: rocm, debug, debugger, api, lib, install, debugger, tool

.. _rocgdb-installation:

******************************
Install ROCm Debugger (ROCgdb)
******************************

For advanced workflows, source builds, or custom configurations, see
`Build the AMD ROCm Debugger <https://github.com/ROCm/ROCgdb/blob/amd-staging/README-ROCM.md#build-the-amd-rocm-debugger>`__.

.. _rocgdb-system-requirements:

System requirements
===================

Before you begin, check that your system meets these requirements.

Host
----

Linux on x86-64. ROCgdb for Windows is released separately, with its own
documentation and support matrix; see `AMD ROCm debugger for Windows
<https://rocm.docs.amd.com/projects/install-on-windows/en/latest/how-to/debugger-windows.html>`__.

GPU architectures
-----------------

For the GPUs that ROCm supports, see the :doc:`ROCm compatibility matrix
<rocm:compatibility/compatibility-matrix>`. After you install ROCgdb,
``info agents`` shows the GPU's name in the **Device Name** column and its LLVM
target, such as ``gfx90a``, in the **Architecture** column.

Some features don't work on every architecture. See
:ref:`Known limitations <rocgdb-kl-limitations>`. For the architectures that
ROCgdb recognizes, including generic targets such as ``gfx11-generic``, see the
:gdb-guide:`architectures list in the ROCgdb user guide
<AMD-GPU.html#AMD-GPU-Architectures>`. ROCgdb reports ``gfx1250`` for both
plain and strict-compiled code; ``gfx1250-strict`` is a compiler target name,
not a name that appears in ``info agents``.

Source languages
----------------

ROCgdb supports the following source languages.

.. list-table::
   :header-rows: 1

   * - Language
     - Support
   * - HIP
     - Supported. Work-items map to lanes in a wave.
   * - Assembly
     - Assembly code kernels are supported.
   * - OpenCL, Fortran, and others
     - Breakpoints, stepping, registers, and memory work, but values aren't
       printed with language-aware formatting. The code must be built for Code
       Object V3 or later with DWARF 4 debug information.

See :gdb-guide:`source languages <AMD-GPU.html#AMD-ROCm-Source-Languages>` in
the ROCgdb user guide.

.. _install-rocm:

Install the ROCm Core SDK
=========================

ROCgdb is included with the ROCm Core SDK on Linux. For the most
complete installation, we recommend that developers use the
``amdrocm-core-sdk`` meta package.

For instructions, see :doc:`Install AMD ROCm <rocm:install/rocm>`. Use the
selector panel on that page to view instructions appropriate for your system
environment.

.. _install-base:

Install ROCm debuggers on Linux
===============================

Alternatively, if you want to install ROCgdb as part of the ROCm
Debugger package (a subset of the ROCm Core SDK ``amdrocm-core-sdk``) without
additional ROCm libraries and tools, install the ``amdrocm-debugger`` package.
This includes the ROCm debuggers, dependencies, and base packages.

1. Complete the :doc:`ROCm installation prerequisites <rocm:install/rocm>` to
   install dependencies and configure GPU access permissions.

2. Install the ROCm Debugger package that matches your desired ROCm version.
   Package names use the following format:

   .. code-block:: shell-session

      amdrocm-debugger<rocm_version>

   Where ``<rocm_version>`` is the ROCm Core SDK version to install. Omit this
   suffix to install the latest available version.

   For example, to install the latest ROCm Debugger package release for
   supported GPU architectures:

   .. tab-set::

      .. tab-item:: Debian-based distros

         .. code-block:: bash

            sudo apt install amdrocm-debugger

      .. tab-item:: RHEL-based distros

         .. code-block:: bash

            sudo dnf install amdrocm-debugger

      .. tab-item:: SLES

         .. code-block:: bash

            sudo zypper install amdrocm-debugger

.. _install-nightly:

Install a nightly build
=======================

The `TheRock <https://github.com/ROCm/TheRock>`__ build system also publishes
nightly builds for the ROCm Core SDK and its components, including ROCgdb. See
`Nightly release status
<https://github.com/ROCm/TheRock#nightly-release-status>`__ for details.

