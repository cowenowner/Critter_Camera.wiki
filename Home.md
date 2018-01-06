# Welcome to the Critter_Camera wiki!

Turn your [Raspberry Pi](https://www.raspberrypi.org/) into an excellent wildlife camera capable of night vision and of using two cameras: a standard raspicam and a usb camera. All of the code is in Python. ![](https://www.dropbox.com/home/foldershare/motion_cam_pics/keepers/Bobcats?preview=capture_20170217_104102_1.jpg)

I've tried to create an initial version of the code that is stripped down to the essentials so that beginners can get their teeth cut on the [Raspberry Pi](https://www.raspberrypi.org/) and with Python. Much of the code is inspired or borrowed from pyimagesearch.com so please check this excellent site out.

[Photos from the Critter Camera (and a few other cameras)](https://www.dropbox.com/sh/23swkp64d1wcfy9/AABIgJ83Qq29smxdq_OFzsEwa?dl=0)


# Future Directions
* Fix the strange issues with the usb camera where it saturates most frames during the day but works fine at night. Perhaps its the drivers, perhaps its my particular choice of camera - not sure. This prevents the usb camera from being used during the day.
* Find a way to detect movement from wind alone. Windy days can lead to far too many false positives.
* Incorporate a motion sensor - like the ones in commercial wildlife cameras.