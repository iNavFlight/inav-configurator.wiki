This version of INAV Configurator is intended to be used __only__ with [INAV firmware 5.0 families](https://github.com/iNavFlight/inav/releases). _INAV 4.x and below_ are not supported at all!

# Very important!!

> This release of INAV Configurator works **only** with INAV 5.0! It will not connect to INAV 4.x at all!

## INAV 4.x to INAV 5.0 firmware update procedure

1. Use INAV Configurator 4.x CLI to make a `diff` of the current configuration
2. Store the `diff` output
3. Download INAV Configurator 5.0 and flash INAV 5.0 firmware with `FULL CHIP ERASE`
4. Connect with INAV Configurator and restore the `diff` with the CLI tab

# Important changes



# Known issues
* none

<table>
  <tbody>
<tr>
<td><img width="48" src="https://discord.com/assets/f9bb9c4af2b9c32a2c5ee0014661546d.png"></td>
<td><a href="https://discord.gg/peg2hhbYwN" target="_blank">INAV Discord Server</a></td>
</tr>
    <tr>
      <td><img src="https://upload.wikimedia.org/wikipedia/commons/c/cd/Facebook_logo_%28square%29.png" width="48"></td>
      <td><a href="https://www.facebook.com/groups/INAVOfficial">INAV Official on Facebook</a></td>
    </tr>
  </tbody>
</table>

Support developers for free by checking out from the following stores after having clicked on the following links:

<table>
  <tbody>
    <tr>
      <td><img src="https://lh3.googleusercontent.com/TiHXyUiZ2COk7OmceBgo1qeRN2APAjWL5qUydGc-U3LqkJb3n13EhYEJ8Dpz_IACNHU" width="55"></td>
      <td><a href="https://inavflight.com/shop/u/bg">Support us on Banggood</a></td>
    </tr>
  </tbody>
</table>

# Important notes


* always read [README.md](https://github.com/iNavFlight/inav-configurator/blob/master/README.md)
* on Linux you have to make `chrome_crashpad_handler` executable:
   * `inav-configurator `chmod +x inav-configurator``
   * `chrome_crashpad_handler `chmod +x chrome_crashpad_handler``

# Moved functionality
- 3D motor configuration moved from **Configuration** to **Outputs**
- Craft name moved from **Configuration** to **OSD**
- GPS configuration moved from **Configuration** to **GPS**

# What's Changed
* Added some comparative operations to Programming by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1445
* Mission control change planer to planner by @breadoven in https://github.com/iNavFlight/inav-configurator/pull/1409
* Battery cells in logic conditions by @kernel-machine in https://github.com/iNavFlight/inav-configurator/pull/1448
* Added ordering for operations in programming by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1446
* Update settings.js by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1444
* Removed multiple units in the Advanced Tuning tab by @COOK1EK1W1 in https://github.com/iNavFlight/inav-configurator/pull/1416
* Updated mixer by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1452
* Enhance and extend units conversion by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1451
* Resolving issue #1319 - Serial port is not visible on some Windows versions by @SunjunKim in https://github.com/iNavFlight/inav-configurator/pull/1415
* Move GPS configuration to GPS tab by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1458
* Drop MSP_CF_SERIAL_CONFIG and MSP_SET_CF_SERIAL_CONFIG by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1459
* Move current meter config to MSP_CURRENT_METER_CONFIG by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1460
* Drop MSP_BF_CONFIG in favor of MSP_BOARD_ALIGNMENT by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1461
* drop BF_CONFIG MSP frame by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1462
* Revert "Resolving issue #1319 - Serial port is not visible on some Windows versions" by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1466
* remove not needed dependency by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1467
* Add support to configure LED strip to modify color with RC channel by @jeffhendrix in https://github.com/iNavFlight/inav-configurator/pull/1406
* Fixed almost empty battery icon for Vision font by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1468
* Dzikuvx msp layer cleanups by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1470
* Re-arrange and change labels for landing. by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1477
* Fixed multiple hide DJI unused elements toggles by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1480
* CLI reboot on disconnect fix by @breadoven in https://github.com/iNavFlight/inav-configurator/pull/1478
* Updated firmware flasher search by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1479
* Improved alignment of inputs and labels by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1481
* Path more cases that lead to inproper MSP version select by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1482
* Fix MSP lengths by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1484
* Blackbox gui for fields by @kernel-machine in https://github.com/iNavFlight/inav-configurator/pull/1485
* Dynamic airplane mixer images by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1486
* Add props in configuration to mixer page by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1489
* PID Tuning Confirmations by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1488
* Apply mixer together with Defaults by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1487
* CLI command buttons by @breadoven in https://github.com/iNavFlight/inav-configurator/pull/1490
* Highlight parameters that change with profiles or battery profiles by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1464
* Magnetometer tab alignment tool by @kernel-machine in https://github.com/iNavFlight/inav-configurator/pull/1499
* Magnetometer Tab without iFrame [do not merge yet] by @ThisIsJustARandomGuy in https://github.com/iNavFlight/inav-configurator/pull/1449
* Inverted prop figures by @kernel-machine in https://github.com/iNavFlight/inav-configurator/pull/1496
* update README for Linux/libatomic by @stronnag in https://github.com/iNavFlight/inav-configurator/pull/1503
* Update check now obeys settings checkbox by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1502
* BLE, TCP and UDP Support by @Scavanger in https://github.com/iNavFlight/inav-configurator/pull/1498
* Make reverse props option only appears on multirotor platforms by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1504
* Add flight axis overrides to programming framework by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1505
* Add switch indicator elements to the OSD by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1429
* Craft name enhancments by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1506
* Enhance mAh Used OSD Element by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1475
* Added idle delay to Advanced Tuning by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1508
* Add rangefinder entries to logic conditions by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1510
* Set default failsafe procedure on MR to DROP by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1511
* Moved font select/upload box by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1507
* Increase Logic Conditions to 64 by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1514
* PID sliders by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1513
* Universal Sliders for Settings framework by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1516
* Added Fixed Wing TPA Time Constant to in flight adjustments by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1515
* Fix colours and labels bug in the mixer by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1520
* Move the 3D config to Outputs tab by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1519
* Added fw level trim to in flight adjustments by @MrD-RC in https://github.com/iNavFlight/inav-configurator/pull/1517
* MR defaults update by @DzikuVx in https://github.com/iNavFlight/inav-configurator/pull/1518

# New Contributors
* @COOK1EK1W1 made their first contribution in https://github.com/iNavFlight/inav-configurator/pull/1416
* @SunjunKim made their first contribution in https://github.com/iNavFlight/inav-configurator/pull/1415
* @jeffhendrix made their first contribution in https://github.com/iNavFlight/inav-configurator/pull/1406
* @ThisIsJustARandomGuy made their first contribution in https://github.com/iNavFlight/inav-configurator/pull/1449