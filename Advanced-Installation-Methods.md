### Install the speaker only

If you just want to install pi-topPULSE's integrated speaker detection, The following commands will install both the Python 2 and Python 3 libraries:

    sudo apt-get update
    sudo apt-get install pt-pulse-speaker
    sudo reboot

If you just want to install the Python libraries for Python 2 and 3, you have a couple of choices. You can install either using `apt-get` or `pip`.

To install via `apt-get`, run the following:

    sudo apt-get update
    sudo apt-get install python-pt-pulse python3-pt-pulse

To install via `pip`, run the following:


#### Install for Python 3:

Install `pip`:

        sudo apt-get install python3-pip python3-dev

Install `pt-pulse`:

        sudo pip3 install pt-pulse

#### Install for Python 2:

Install `pip`:

        sudo apt-get install python-pip python-dev

Install `pt-pulse`:

        sudo pip install pt-pulse


## Not Recommended: Install manually

For those of you who like to get your hands dirty, or don't want a full installation, we have included some instructions to provide this functionality yourself. Under the hood, this is all that the `pt-pulse` package is doing anyway.

### Configuring your Raspberry Pi for pi-topPULSE's speaker
In order for sound to come out of the pi-topPULSE, the operating system needs to be outputting through the 3.5mm headphone/analog audio output. 

As well as ensuring that sound is coming out of the correct input, pi-topPULSE's speaker requires GPIO pin 13 to be set to alternative mode 0 (ALT0) (also known as PWM mode).

If you want to have the automatic detection and configuration functionality (change audio output if necessary, change pin 13 mode) of the `pt-pulse-speaker` package without installing it directly, you can do this yourself. See the [audio](https://github.com/pi-top/pi-topPULSE/tree/master/audio) folder for more information on how to do this.

If you're hellbent on doing this yourself, this can be done in a few different ways; if you are using a Raspbian-based operating system (including pi-topOS), then it is easiest to use `wiringpi`.

If `wiringpi` is not installed, run the following command first (with two ampersands '&'):

    sudo apt-get update && sudo apt-get install wiringpi

Once you have `wiringpi` installed, then simply open a terminal window and run:

    gpio -g mode 13 pwm

This will configure the pin correctly. This will get reset on a reboot.

### Installing the `ptpulse` Python Library

Download `ptpulse.py` from [here](https://github.com/pi-top/pi-topPULSE/tree/master/library). Put this file in `/usr/lib/python2.7/dist-packages/` for Python 2 and `/usr/lib/python3/dist-packages/` for Python 3.
