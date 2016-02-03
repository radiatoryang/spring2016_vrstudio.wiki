#### This is a course respository for the NYU Game Center class "VR Studio", Spring 2016
#### DO NOT EDIT THIS SECTION
#### DO NOT EDIT OR DELETE YOUR CLASSMATES' ADDITIONS

JOIN THE CLASS SLACK: https://spring2016-nyuvr.slack.com
- use your first name as your username
- sign-up with your nyu.edu e-mail address
- use the class Slack for all communication from now on
- get the Slack Desktop client https://slack.com/downloads

DOWNLOAD UNITY, FREE PERSONAL VERSION IS OK, DO NOT PIRATE UNITY
- http://unity3d.com/get-unity
- we will be using MonoDevelop in class
- VERY IMPORTANT: WHEN INSTALLING UNITY, MAKE SURE YOU ALSO INSTALL PLATFORM SUPPORT FOR: Windows, Mac OSX, WebGL
- SERIOUSLY, CHECK THOSE BOXES WHEN YOU INSTALL IT

### HOW TO SUBMIT: READING RESPONSES
- click on the reading for the week in the Wiki sidebar to the right

***
### ADD YOUR EDITS BELOW HERE ==============
***

# WEEK 2, due Feb 8

![allegory of the cave](https://dl.dropboxusercontent.com/u/19887116/allegory.jpg)

### build a cave allegory experience in Unity
- learn about the allegory of the cave https://www.youtube.com/watch?v=Xkkarygi650
- using the Unity terrain tool and Environment package, build a cave and a landscape (remember: there cannot be holes in a terrain, the "cave" will have to be built out of cubes on top of a terrain)
- the player should start in the cave, facing the wall
- the cave should have a light source, and objects moving behind the player, and casting shadows onto the cave wall
- the player should be able to turn around and hold spacebar to leave the cave, and achieve philosophical transcendence in the sunlight
- MAKE SURE YOU ENABLE SHADOWS ON YOUR DIRECTIONAL LIGHT + TORCH LIGHT

### install and activate Maya 2016 (free 3 year license with @nyu.edu email address) http://www.autodesk.com/education/free-software/maya

### read Hamlet on the Holodeck ch. 1 (check Slack for PDF excerpt)

***

***

# WEEK 01 homework / lab, due FEBRUARY 1st (next Monday)
- sign-up on the class Slack (link above)
- bring your laptop from now on, especially on wednesday
- install Oculus runtime 0.8 (Windows) or 0.5 (OSX) https://developer.oculus.com/downloads/ (OSX users: it is highly recommended to install Windows and use that for Oculus development; talk to Kevin Spain for a Windows 7 installation USB)
- check out a DK2 from Game Center, and try to run the test scene in the Oculus Configuration Utility
- install, download, and activate Unity v5.3.1p4 http://unity3d.com/unity/qa/patch-releases
- watch + respond, Star Trek The Next Generation episode 1x15 “11001001” (free on Hulu: http://www.hulu.com/watch/441981)

# GENERAL VR INSTALLATION PROCESS (WINDOWS)
- if you have a Geforce GPU, install latest nvidia GPU drivers https://developer.nvidia.com/gameworks-vr-driver-support
- restart computer
- install Oculus Runtime 0.8 (uninstall and reinstall if you already installed it before)
- restart computer
- plug in the DK2 USB and HDMI (you don't need the camera yet)
- open Oculus Config Utility, make sure it detects the DK2
- if it detects DK2, create a user profile (press "+" at bottom of the window)
- when you have a user profile, you can now try "Demo Scene"

## WINDOWS TROUBLESHOOTING
- if you have any "DisplayLink" drivers installed, uninstall them
- if you have any Nvidia 3D / surround settings enabled, disable it

# WINDOWS, NUCLEAR OPTION: use old runtime and old Unity version from 2014 (it won't be pretty, but it will work)
- uninstall any previous Oculus runtime
- install Oculus runtime 0.4.4 https://developer.oculus.com/downloads/pc/0.4.4-beta/Oculus_Runtime_for_Windows/
- in a separate folder from your Unity 5 installation, install Unity 4.x http://unity3d.com/get-unity/download/archive
- download the Oculus 0.4.4 Unity integration https://dl.dropboxusercontent.com/u/19887116/ovr_0.4.4_unity.zip, then unzip the .unitypackage
- open Unity 4.x, make a new project, then import the .unitypackage (Import > Custom Package)

# MAC OSX TROUBLESHOOTING: 

### "Health and Safety warning does not disappear when playing in Unity" >> how to disable the warning

1) in MAC OSX terminal, type:
launchctl setenv Oculus_LibOVR_HSWToggleEnabled 1

2) then in Oculus Config Util, click "Advanced" button
and disable the Health Safety Warning checkbox