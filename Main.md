Hi! I put up a WIP port for the Samsung Galaxy J3 (2017), SM-J330F (Exynos 7570):
https://github.com/physxdevice/postmarketos-sm-j330f

It runs on Samsung's downstream 3.18 kernel, built on top of the j4lte package.
Working on my unit: display, touchscreen, X11 on fbdev (XFCE ran), USB networking.
Not done: Wi-Fi, audio, modem, cameras, etc.

I'm not going to take it to mainline myself, so I'm sharing the patches and notes
in the hope someone with this phone or another Exynos 7570 device picks it up.
Note: most of the code was written by an AI assistant, I did the testing on a real
device. Patches are not reviewed by anyone, please read them before using.

Any pointers on whether a downstream device like this can go into pmaports, and what
a proper device-samsung-<codename> package would need, are welcome.