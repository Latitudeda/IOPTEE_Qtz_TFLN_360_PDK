auto_transition.py
====================

Define the transition between different waveguide types.

In **IOPTEE_Qtz_TFLN_360 PDK**, a linear taper will be added between two waveguides of the same type with different widths. The ``SLOPE`` of taper is default to be 0.06.

Users are allowed to define the taper and set ``DEFAULT`` to their own specific transition policy. Please see ``gpdk > components > transition`` for more examples.