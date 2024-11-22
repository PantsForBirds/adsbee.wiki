1. Connect your ADSBee to a computer via a USB-C cable. Make sure to use a cable that has data wires, not just power!
2. Press the button labelled “BT” and keep it held down. Press and release the button labelled “RST”. Release the button labelled “BT”. The ADSBee 1090 should show up as a USB mass storage device.
<p align="center" width="100%">
<img src="https://github.com/user-attachments/assets/263032e6-63d2-4719-94a8-07ed335955a3" width="50%" align="center">
</p>

3. Go to the [ADSBee Firmware Releases](https://github.com/CoolNamesAllTaken/adsbee/releases) page and download the most recent firmware release. All you need is the file ending in “.uf2” (e.g. “combined.uf2”).
4. Drag and drop the .uf2 file into the ADSBee USB mass storage device and wait for it to finish loading. The USB mass storage device should automatically eject when the firmware update is complete.
5. Leave the ADSBee plugged in to your computer while it updates the firmware stored on the ESP32. This should take about a minute; the indicator lights may do some funky things while the firmware is being upgraded. When the orange NETWORK LED begins flashing regularly (at about 5Hz), indicating stable communication between the RP2040 and the ESP32, the firmware update has completed and your device can be unplugged or used as usual.
6. Optional: Check your firmware version by [connecting to the CLI](https://pantsforbirds.com/adsbee-1090/quick-start/#connect-to-cli) and sending `AT+DEVICE_INFO?`.

>[!NOTE]
A network bootloader is coming soon! Once installed, it will enable device firmware to be updated without the need for a physical USB connection. Stay tuned!