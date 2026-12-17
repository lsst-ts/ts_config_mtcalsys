v0.16.1 (2026-12-17)
====================

Other Changes and Additions
---------------------------

- Updated laser_turned_off config in TunableLaser to have the correct laser. (`RSO-994 <https://rubinobs.atlassian.net/browse/RSO-994>`_)
- Updated the u and y band LEDs in LEDPRojector to M365L3 and M1100L1. (`RSO-1236 <https://rubinobs.atlassian.net/browse/RSO-1236>`_)


v0.16.0 (2026-09-30)
====================

New Features
------------

- Updated the host name for the LEDPRojector on the summit (`DM-47592 <https://rubinobs.atlassian.net/browse/DM-47592>`_)
- Updated CBP configuration with the names of the masks for ComCam (`DM-47675 <https://rubinobs.atlassian.net/browse/DM-47675>`_)
- Increased CBP config to v2 (`DM-47830 <https://rubinobs.atlassian.net/browse/DM-47830>`_)
- Updated LED name for i band: M780LP1 to M810L3 (`DM-49971 <https://rubinobs.atlassian.net/browse/DM-49971>`_)
- Updated identifier to the true IP address for MTReflector (`DM-51034 <https://rubinobs.atlassian.net/browse/DM-51034>`_)
- Adding a serial number to LinearStage and updated a stage name. (`DM-52696 <https://rubinobs.atlassian.net/browse/DM-52696>`_)
- Changed M970L4 to M1050L4 in all LEDProjector yaml files, aligned with the current setup. (`DM-52785 <https://rubinobs.atlassian.net/browse/DM-52785>`_)
- Changed Tunable laser from Main to Stubbs type. (`RSO-188 <https://rubinobs.atlassian.net/browse/RSO-188>`_)
- Adding flatfield reflector configuration (`dm-43456 <https://rubinobs.atlassian.net/browse/dm-43456>`_)
- Adding V2 to LEDProjector to handle addition of dac mapping feature (`dm-43459 <https://rubinobs.atlassian.net/browse/dm-43459>`_)


Bug Fixes
---------

- Changed M780LP1 to M730L5 in LEDProjector config (`DM-50341 <https://rubinobs.atlassian.net/browse/DM-50341>`_)
- CSC wants the identified to be the IP number rather than name, changed that. (`DM-51119 <https://rubinobs.atlassian.net/browse/DM-51119>`_)
- changing LED list for base teststand. (`RSO-840 <https://rubinobs.atlassian.net/browse/RSO-840>`_)


Documentation
-------------

- Adding towncrier (`dm-43456 <https://rubinobs.atlassian.net/browse/dm-43456>`_)
