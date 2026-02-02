# PDA PS6 Repository

This repository provides additional support for AquaLink PDA PS6.

* Branch: Master         - Sync'ed to AqauLinkD repository
* Branch: pda-ps6-dev-v3 - PDA PS6 support based on version 3.0.0
* Branch: pda-ps6-dev-v3.0.3 - PDA PS6 support based on version 3.0.3
* Branch: pda-ps6-dev-v3.0.3b - PDA PS6 support based on version 3.0.3. This is a clean up of the code.

All other branches are outdated.

## Branch: pda-ps6-dev-v3.0.3b

* Support for light selection with HomeKit
* Additional robustness fix
* Support showing Acid Tank and pH Alarm in Web Manager tiles
  * This assumes that you have https://github.com/locnho/chem-feeder-mqtt running.
* For reliability, set "pda_force_home_onprogram=YES"

