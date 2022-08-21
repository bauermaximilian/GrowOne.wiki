To install the application on your ESP32, you will need **Visual Studio 2022 Community Edition**
(or better) with the **nanoFramework extension** and the firmware flasher CLI tool **nanoff** 
installed. The ESP32 should then be flashed with the most recent nanoFramework firmware.
See the [official documentation](https://docs.nanoframework.net/content/getting-started-guides/getting-started-managed.html) 
on how to do that.

After this is done, open the **GrowOne** solution in Visual Studio, switch to the nanoFramework 
"Device Explorer" window (found in View > Other Windows > Device Explorer), select your device and
set up the Wifi connection by clicking on the "Edit Network Configuration" button and switching to 
the "Wi-Fi profiles" tab. Make sure to set the "Options" drop-down to "Auto connect"!

Then, you can either build and deploy the project to the device - or run it directly from 
Visual Studio. For debugging (and seeing status messages in the debug output), make sure to use 
the "Debug" mode - for deploying, the "Release" mode should be used (which works faster and 
doesn't output debug messages) and the device should be restarted.

If everything went well, you should now be able to access the web interface by entering 
``http://[DEVICE_IP]`` into your browser (HTTPS is currently _not_ supported). As there is no 
password configured by default, just click "Login" - and you should be seeing the "Stats" screen. 
If no sensors are currently connected to the device, only two (invalid) readings will be displayed. 
Switch to the "Settings" tab - and see the pins currently configured for the various supported 
components at the bottom of the page. It is recommended to write down the default pin numbers 
for each component, turn off the device and connect the components accordingly (see instructions 
below). After turning the device on again, any readings from the new sensors should appear on the 
"Stats" page.

If a piezo buzzer was already connected, the state of the device will be communicated via 
different audio signals. The start of the initialisation sequence will be indicated by a single 
beep, the completion of the initialisation - meaning that the device is connected to the Wifi and 
the web interface was started - is indicated by a rising sequence of two beeps. Restarting the 
device will play a sequence of two descending beeps. A serious error is indicated by 4 descending 
beeps and is usually followed by a device reboot.