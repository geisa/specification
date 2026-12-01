..
  Copyright 2025-2026, Contributors to the Grid Edge Interoperability &
  Security Alliance (GEISA), a Series of LF Projects, LLC
  This file is licensed under the Community Specification License 1.0
  available at:
  https://github.com/geisa/specification/blob/main/LICENSE.md or
  https://github.com/CommunitySpecification/Community_Specification/blob/main/1._Community_Specification_License-v1.md
  SPDX-License-Identifier: Community-Spec-1.0

.. This appendix provides incorporates the schemas into the PDF / HTML output
   for the specification; however, the source of truth is the .json or .proto
   files themselves.

Schema Appendix
---------------

This schema appendix is provided as a convenience to allow readers of the GEISA
specification to review the schemas as part of reviewing the specification.


.. note::

   The **official** GEISA schemas are maintained within the GEISA github
   repository: `<https://github.com/geisa/specification>`_.  This chapter is
   generated programmatically from the github repository, so there should *not*
   be any differences; however, if there is a discrepancy between this chapter
   and the files stored in the github repository, the files on the github
   repository are authorative.


|geisa-landscape|

JSON Schemas
============

Application Manifest Schema
~~~~~~~~~~~~~~~~~~~~~~~~~~~
.. literalinclude:: ../schemas/geisa-application-manifest-schema.json

Firmware Manifest Schema
~~~~~~~~~~~~~~~~~~~~~~~~
.. literalinclude:: ../schemas/geisa-firmware-manifest-schema.json

Protobuf Schemas
================

Actuator
~~~~~~~~
.. literalinclude:: ../schemas/actuator.proto

Application Messaging
~~~~~~~~~~~~~~~~~~~~~
.. literalinclude:: ../schemas/app-message.proto

Connectivity Status
~~~~~~~~~~~~~~~~~~~
.. literalinclude:: ../schemas/conn-status.proto

Discovery
~~~~~~~~~
.. literalinclude:: ../schemas/discovery.proto

GEISA Status
~~~~~~~~~~~~
.. literalinclude:: ../schemas/geisa-status.proto

Application Manifest
~~~~~~~~~~~~~~~~~~~~
.. literalinclude:: ../schemas/manifest.proto

Metered Quantities
~~~~~~~~~~~~~~~~~~
.. literalinclude:: ../schemas/metered_quantities.proto

Sensors
~~~~~~~
.. literalinclude:: ../schemas/sensor.proto

Waveform
~~~~~~~~
.. literalinclude:: ../schemas/waveform.proto


GEISA LwM2M Schemas
===================

Application Messages
~~~~~~~~~~~~~~~~~~~~
.. literalinclude:: adm/external/lwm2m-registry/3600.xml

Host Monitoring
~~~~~~~~~~~~~~~
.. literalinclude:: adm/external/lwm2m-registry/3601.xml

Application Accounting
~~~~~~~~~~~~~~~~~~~~~~
.. literalinclude:: adm/external/lwm2m-registry/3602.xml

Application Monitoring
~~~~~~~~~~~~~~~~~~~~~~
.. literalinclude:: adm/external/lwm2m-registry/3604.xml

Platform Monitoring
~~~~~~~~~~~~~~~~~~~
.. literalinclude:: adm/external/lwm2m-registry/3605.xml

Platform Effective Configuration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
.. literalinclude:: adm/external/lwm2m-registry/3606.xml

Platform Requested Configuration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
.. literalinclude:: adm/external/lwm2m-registry/3607.xml

Platform Component Monitoring
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
.. literalinclude:: adm/external/lwm2m-registry/3608.xml

|geisa-pyramid|
|geisa-landscape-end|
