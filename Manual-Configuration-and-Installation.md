For those of you who like to get your hands dirty, or don't want a full installation, we have included some instructions to provide this functionality yourself. Under the hood, this is all that the `pt-pulse` package is doing anyway.

**NOTE:** _If you are running pi-topOS, you do not need to worry about this - everything is already included!_

## Configuring Raspbian for pi-topPULSE

### Supporting initialisation

I2C is required to communicate with the function-enabling IC as part of initialisation. The simplest way to do this is by running `raspi-config`, selecting `Interfacing Options` → `I2C` → Select "Yes" to enabling I2C.

### LEDs and Microphone (UART/serial)

The included version of Pyserial on Raspbian on Python 3 does not support custom baud rates, which is required for LEDs to work. Run the `upgrade-python3-pyserial` script in the [manual-install](/manual-install/@master) folder to update to the latest version of Pyserial.

You will also need to enable UART. The simplest way to do this is by running `raspi-config`, selecting `Interfacing Options` → `Serial` → Select "No" to enabling a login shell accessible over serial  → Select "Yes" for enabling serial port hardware.

### Speaker (I2S)
######################################
# This section is under construction #
######################################
<!--I2S and volume control configuration can be found as part of the general pi-top peripheral configuration.
* ENABLING VOLUME CONTROL
	* `/usr/sbin/alsactl -f /etc/pi-top/.i2s-vol/hifiberry-alsactl.restore restore`

* I2S enable/disable
	* `pt-i2s`-->

### Making the `ptpulse` Python library accessible

Download the library files from [here](/library/ptpulse@master).
To use them, you can can either be placed in the same location as any file that you want to run (such as a routine for initialising the device), or inside of a directory that is in your [module search path](docs.python.org/2/tutorial/modules.html#the-module-search-path), allowing them to be accessed globally. The simplest places to put them are `/usr/lib/python2.7/dist-packages/ptpulse/` for Python 2 and `/usr/lib/python3/dist-packages/ptpulse/` for Python 3.

## Using the software library to manually initialise pi-topPULSE

To use them, you can can either be placed in the same location as any file that you want to run (such as a routine for initialising the device), or inside of a directory that is in your [module search path](docs.python.org/2/tutorial/modules.html#the-module-search-path), allowing them to be accessed globally. The simplest places to put them are `/usr/lib/python2.7/dist-packages/ptpulse/` for Python 2 and `/usr/lib/python3/dist-packages/ptpulse/` for Python 3.

## Using the software library to manually initialise pi-topPULSE

### Making the `ptpulse` Python library accessible

Download the library files from [here](https://github.com/pi-top/pi-topPULSE/tree/master/library/ptspeaker).
To use them, they can either be placed in the same location as any file that you want to run (such as a routine for initialising the device), or inside of a directory that is in your [module search path](https://docs.python.org/2/tutorial/modules.html#the-module-search-path), allowing them to be accessed globally. The simplest places to put them are `/usr/lib/python2.7/dist-packages/ptpulse/` for Python 2 and `/usr/lib/python3/dist-packages/ptpulse/` for Python 3.

## Using the software library to manually initialise pi-topPULSE

Once you have placed the library files in a suitable location, you can now initialise the device yourself using the included `configuration.py`.

Assuming that you have done this correctly, you should be able to initialise the pi-topPULSE with a Python program that looks something like this:

```
from ptpulse import configuration as ptpulsecfg

if ptpulsecfg.reset_device_state(True):
	print("Successfully enabled pi-topPULSE")
else:
	print("Failed to enable pi-topPULSE")
```
**NOTE: this assumes that the library is in a directory called** `ptpulse` **- change in the code as appropriate, if required.**

This function will configure the pi-topPULSE to default values, enabling all functionality.

## Using pi-topPULSE in projects
 		 
You are now ready to use the pi-topPULSE! Check out the [examples](/examples@master) folder to get some inspiration of how you can use it.