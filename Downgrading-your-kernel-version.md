# Why do I have to downgrade my Linux kernel version?

Due to the following [Linux kernel issue](https://github.com/raspberrypi/linux/issues/1855), if you are running Linux kernel version 4.9.x, pi-topPULSE may not be fully functional. Until the issue is resolved it is necessary to downgrade your kernel version.

We will be tracking this issue and will update this page once it is fully resolved. From then on you'll be able to update the latest version without losing pi-topPULSE functionality.

# What is my kernel version?

You can find out your kernel version by opening the terminal and running `uname -r`. If it is 4.9.x or higher you'll need to downgrade it.

# How do I downgrade my kernel version?

Open the terminal and run the following command:

    sudo rpi-update 52241088c1da59a359110d39c1875cda56496764

This will downgrade your kernel to version 4.4.50-v7+. You need to reboot in order for this change to take effect.

# Is this permanent?

No, as soon as the issue in the Linux kernel is resolved you will be able to upgrade your version to the latest without issue. If you are running pi-topOS this will happen via the normal update notification in the dashboard. If you are running another Raspbian-based distro you'll need to lookup the documentation for how you would normally run software updates.