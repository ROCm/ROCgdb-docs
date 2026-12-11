.. meta::
   :description: Source-level debugger for Linux based on the GNU Debugger
   :keywords: ROCgdb documentation, AMD ROCm Debugger documentation

.. _index:

======================
ROCgdb documentation
======================

This is the documentation for AMD ROCm Debugger (ROCgdb) for Linux, which is the AMD source-level debugger based on the `GNU Debugger (GDB) <https://www.sourceware.org/gdb/documentation/>`_. For documentation on ROCgdb for Windows, see `AMD ROCm debugger for Windows <https://rocm.docs.amd.com/projects/install-on-windows/en/latest/how-to/debugger-windows.html>`_. ROCgdb enables heterogeneous debugging on the ROCm software that consists of an x86-based host architecture along with
commercially available AMD GPU architectures supported by the :doc:`AMD Debugger API
Library (ROCdbgapi) <rocdbgapi:index>`. ROCdbgapi is included with ROCm.

ROCgdb provides the following features:

- Debugs ROCm applications running on AMD GPU-supported hardware.
- Debugs applications without the potential variations introduced by simulation and emulation environments.
- Offers a seamless debugging environment that allows simultaneous GPU and CPU code debugging within the same application, just like programming in :doc:`HIP <hip:index>`, which is a seamless extension of C++ programming.
- Additional features to support debugging ROCm device code on top of the existing GDB debugging features, which are inherently present for debugging the host code.
- Supports :doc:`HIP <hip:index>` kernel debugging.
- Allows you to set breakpoints, single-step ROCm applications, and inspect and modify the memory and variables of any given thread running on the hardware.

The code is open source and hosted at: https://github.com/ROCm/ROCgdb

.. only:: html

   .. container:: rocgdb-arch-figure

      .. raw:: html
         :file: _static/rocgdb-architecture.svg

      ROCgdb reads state at every level, from a host source line down to a single lane on the GPU. Select a layer or ROCgdb to open a related page.

.. grid:: 2
  :gutter: 3

  .. grid-item-card:: Install

    * :ref:`Install ROCgdb <rocgdb-installation>`
    * `Build from source <https://github.com/ROCm/ROCgdb/blob/amd-staging/README-ROCM.md#build-the-amd-rocm-debugger>`__

  .. grid-item-card:: Quick reference

    * :ref:`Debug your first HIP kernel <rocgdb-first-hip-kernel>`
    * :ref:`GPU execution state in ROCgdb <rocgdb-gpu-execution-state>`
    * :ref:`Commands by task <rocgdb-essential-commands>`

  .. grid-item-card:: How to

    * |gdb-user-guide|
    * :ref:`Attach to a running process <rocgdb-attach>`
    * :ref:`setting-third-party`
    * :ref:`debugging-python`

  .. grid-item-card:: Reference

    * :ref:`Known limitations <rocgdb-known-limitations>`
    * |gdb-amd-gpu|
    * |gdb-heterogeneous|

  .. grid-item-card:: Troubleshoot

    * :ref:`Troubleshoot ROCgdb problems <rocgdb-troubleshoot>`
    * :ref:`Kernel breakpoint isn't hit <rocgdb-troubleshoot-breakpoint-not-hit>`
    * :ref:`Wrong results or unexpected values <rocgdb-troubleshoot-wrong-results>`

To contribute to the documentation, refer to
`Contributing to ROCm  <https://rocm.docs.amd.com/en/latest/contribute/contributing.html>`_.

You can find licensing information on the `Licensing <https://rocm.docs.amd.com/en/latest/about/license.html>`_ page.

