# MirrorOS

Thank you very much for supporting the MirrorOS project! MirrorOS is meant to be an interactive interface for smart mirrors and transparent screens that combines a futuristic UI with interesting functionalities.

 **Please be aware that MirrorOS is currently at the "proof of concept" stage. Almost all features are broken/in an early stage**, for a more mature solution (non-interactive) please visit the MagicMirror project here at [https://github.com/MichMich/MagicMirror](https://github.com/MichMich/MagicMirror)

# Hardware

We recommend the following hardware to create an interactive Smart Mirror: 

* Raspberry Pi Model 3
* Computer Monitor or TV Screen (with HDMI input)
* Capacitive Touch Frame (http://bit.ly/2nn4Lo7) or Leap Motion Controller (less accurate because of Mirror reflection)
* Raspberry Pi Camera (for face recognition and later on gesture recognition)
* Two-way Mirror Sheet (http://bit.ly/2mCYJ2J) **A regular mirror WON'T work** .


# Installing on Raspberry Pi

Although MirrorOS currently supports all platforms (thanks to Node and Electron!), it was created with a Raspberry Pi setup in mind. Raspberry Pi computers are very cheap (<$30) and small (can be embedded in a mirror frame).

## Pre-requisites
MirrorOS requires a few libraries and packages to be installed on your system : 
1. Install Python 2.7 or Python 3 (comes pre-installed on Raspberry Pi devices)
2. Install OpenCV 3 (follow this tutorial [http://www.pyimagesearch.com/2016/04/18/install-guide-raspberry-pi-3-raspbian-jessie-opencv-3/](http://www.pyimagesearch.com/2016/04/18/install-guide-raspberry-pi-3-raspbian-jessie-opencv-3/) ) preferably on a fresh Raspberry Pi OS.
3. Install 